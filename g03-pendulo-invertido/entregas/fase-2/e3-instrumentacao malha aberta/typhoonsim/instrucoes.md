# Instruções de Simulação no TyphoonSim — Fase 2, Entrega 03

**Sistema:** Pêndulo Invertido com Instrumentação Inercial (IMU MEMS — classe MPU-6050)
**Arquivos de referência:** `modelo.tse` (esquema TyphoonSim) e `scada.cus` (painel SCADA)
**Versão do ambiente:** TyphoonSim / Typhoon HIL Control Center `2026.4` (dispositivo virtual `HIL404`, método `exact`, solver `DAE`/`BDF`, passo máximo $100\,\mu\text{s}$, `rel_tol = 1e-6`, `abs_tol = 1e-9`)

---

## 1. Requisitos e Especificação do Instrumento

A demanda extraída da dinâmica do pêndulo ($m = 0{,}50\;\text{kg}$, $l = 1{,}00\;\text{m}$, $b = 0{,}05\;\text{N}\cdot\text{m}\cdot\text{s/rad}$, $J = 0{,}50\;\text{kg}\cdot\text{m}^2$, $K = mgl = 4{,}905\;\text{N}\cdot\text{m/rad}$) define a configuração da IMU:

| Requisito / Parâmetro | Valor Especificado | Justificativa |
| :--- | :--- | :--- |
| **Grandezas medidas** | $\theta\;[\text{rad}]$ e $\omega = \dot{\theta}\;[\text{rad/s}]$ | Estados necessários à supervisão e ao controle |
| **Fundo de escala (Giroscópio)** | $\pm 500^\circ/\text{s}$ ($\pm 8{,}7266\;\text{rad/s}$) | Cobre o pico de queda livre ($6{,}55\;\text{rad/s}$) sem saturação |
| **Fundo de escala (Acelerômetro)** | $\pm 2\,g$ ($\pm 19{,}62\;\text{m/s}^2$) | Cobre a aceleração máxima $\|f\| \le 1{,}45\,g$ |
| **Banda de interesse / DLPF** | $0$ a $5\;\text{Hz}$ / DLPF em $42/44\;\text{Hz}$ | $\tau_g = 4{,}8\;\text{ms}$ e $\tau_a = 4{,}9\;\text{ms}$ (atraso total $\approx 6{,}7\;\text{ms} \le 8\;\text{ms}$) |
| **Frequência de amostragem / A/D** | $200\;\text{Hz}$ ($T_s = 5\;\text{ms}$) / $16\;\text{bits}$ | Nyquist em $100\;\text{Hz}$; resolução de $0{,}0153^\circ/\text{s}$ e $61\,\mu g$ |
| **Posição de montagem da IMU** | $r = 0{,}10\;\text{m}$ a partir do pivô | Reduz a interferência de aceleração tangencial ($r\alpha$) e centrípeta ($r\omega^2$) |
| **Constante do filtro complementar** | $\tau_c = 0{,}5\;\text{s}$ (ou $\omega_c = 1/\tau_c$) | Equilibra atenuação de $r\alpha$ com o erro de *bias* ($b_g\,\tau_c$) |

---

## 2. Topologia do Circuito e das Cadeias de Medição (`modelo.tse`)

O esquema é construído exclusivamente com blocos nativos da biblioteca `core` do TyphoonSim, dividido em **planta RLC equivalente**, **caminho de medição ideal** e **caminho de medição real (IMU + filtro complementar)**.

### 2.1 Planta Elétrica Equivalente e Extração de Estados

* **Malha série RLC:** `Fonte_Torque_u` $\rightarrow$ `Amortecimento_R_b` ($0{,}05\;\Omega$) $\rightarrow$ `Velocidade_Angular_i` ($i = \omega$) $\rightarrow$ `Mola_Gravitacional_C` ($0{,}2038736\;\text{F}$) $\rightarrow$ `Inercia_L_J` ($0{,}5\;\text{H}$) $\rightarrow$ `Fonte_Correcao_vg`, fechando a malha de volta a `Fonte_Torque_u.n_node`.
* **Excitação de torque:** `Pulso_On`, `Pulso_Off` e `Torque_Manual` (`SCADA Input`) somam-se em `Soma_Torque` (`signs = "3"`), alimentando `Fonte_Torque_u` e `Probe_Torque`.
* **Leitura dos estados físicos:**
  * **Velocidade angular ideal ($\omega_{\text{ideal}}$):** saída de sinal de `Velocidade_Angular_i` (`Probe_Omega_Ideal`).
  * **Ângulo ideal ($x_{\text{ideal}}$):** saída de `Medidor_Vc` multiplicada por `Ganho_Inv_K` ($1/K = 0{,}2038736$), lida em `Probe_Theta_Ideal`.
  * **Aceleração angular ($\alpha = d\omega/dt$):** obtida diretamente sem derivação numérica medindo a tensão no indutor via `Medidor_VL` ($v_L = J\,\alpha$) seguida de `Ganho_Inv_L` ($1/J = 2{,}0\;\text{H}^{-1}$).

### 2.2 Cadeia do Giroscópio MEMS (Caminho Real de $\omega$)

1. **Erro de fator de escala:** $\omega_{\text{ideal}}$ passa por `Gyro_Ganho` ($1 + \varepsilon_g$).
2. **Adição de *bias*:** soma-se `Gyro_Vies` ($b_g$, `SCADA Input`) no somador `Gyro_Soma_Vies`.
3. **Filtro passa-baixas (DLPF de 1ª ordem) + saturação:** malha realimentada `Gyro_LPF_Erro` (`"+-"`) $\rightarrow$ `Gyro_LPF_Banda` ($\omega_{cg}$) $\rightarrow$ `Gyro_LPF_Integ` com saturação em $\pm 8{,}7266\;\text{rad/s}$ ($\pm 500^\circ/\text{s}$).
4. **Atraso de amostragem/processamento:** segunda malha de 1ª ordem `Gyro_Atraso_Erro` (`"+-"`) $\rightarrow$ `Gyro_Atraso_Banda` ($\omega_{dg}$) $\rightarrow$ `Gyro_Atraso_Integ`, produzindo `Probe_Omega_Real` ($\omega_{\text{real}}$).

### 2.3 Cadeia do Acelerômetro MEMS (Estimação de Inclinação $\theta_{\text{acel}}$)

1. **Aceleração tangencial com interferência:**
   * Parcela tangencial do movimento: $\alpha$ passa por `Acc_Ganho_r` ($r = 0{,}10\;\text{m}$), gerando $r\alpha$.
   * Parcela gravitacional tangencial: o termo $s K \sin x$ (saída de `Ganho_Sinal_s`) passa por `Acc_Ganho_grav` ($-1/J = -2{,}0$), gerando $-s\,g\sin x$.
   * Ambas somam-se em `Acc_Soma_ft` ($f_t$).
2. **Fator de escala e *offset*:** $f_t$ passa por `Acc_Ganho` ($1 + \varepsilon_a$) e soma-se a `Acc_Offset` ($o_a$, `SCADA Input`) em `Acc_Soma_Offset`.
3. **Filtro passa-baixas (DLPF) + saturação:** malha `Acc_LPF_Erro` (`"+-"`) $\rightarrow$ `Acc_LPF_Banda` ($\omega_{ca}$) $\rightarrow$ `Acc_LPF_Integ` com saturação em $\pm 19{,}62\;\text{m/s}^2$ ($\pm 2\,g$).
4. **Atraso de amostragem/processamento:** malha `Acc_Atraso_Erro` (`"+-"`) $\rightarrow$ `Acc_Atraso_Banda` ($\omega_{da}$) $\rightarrow$ `Acc_Atraso_Integ`, cuja saída (`Probe_ft_Real`) é convertida em ângulo pelo ganho `Acc_Ganho_Incl` ($-1/g = -0{,}101937\;\text{s}^2/\text{m}$), gerando `Probe_Theta_Acel` ($\theta_{\text{acel}}$).

### 2.4 Filtro Complementar (Fusão Sensorial para $\theta_{\text{real}}$)

Implementado em tempo contínuo pela malha de realimentação:

1. `CF_Erro` (`"+-"`) calcula a inovação $e_\theta = \theta_{\text{acel}} - \hat{\theta}_{\text{real}}$.
2. `CF_Banda` multiplica $e_\theta$ por $\omega_c = 1/\tau_c$.
3. `CF_Soma` (`"++"`) soma $\omega_c(\theta_{\text{acel}} - \hat{\theta}_{\text{real}})$ com $\omega_{\text{real}}$ (`Probe_Omega_Real`).
4. `CF_Integ` integra a soma resultante, entregando `Probe_Theta_Real` ($\hat{\theta}_{\text{real}}$) e realimentando `CF_Erro.in1`.

---

## 3. Valores Nominais dos Elementos (`modelo.tse` e Relatório)

| Subsistema | Bloco no `.tse` | Tipo (`core/...`) | Parâmetro no `.tse` | Valor Nominal Datasheet / Relatório |
| :--- | :--- | :--- | :--- | :--- |
| **Planta RLC** | `Amortecimento_R_b` | `Resistor` | `0.05` $\Omega$ | $b = 0{,}05\;\text{N}\cdot\text{m}\cdot\text{s/rad}$ |
| **Planta RLC** | `Mola_Gravitacional_C` | `Capacitor` | `0.2038736` F (`V0 = 0.0981` V) | $C = 1/K = 0{,}2038736\;\text{F}$ |
| **Planta RLC** | `Inercia_L_J` | `Inductor` | `0.5` H | $J = 0{,}50\;\text{kg}\cdot\text{m}^2$ |
| **Não linearidade** | `Ganho_Inv_K` / `Ganho_K` | `Gain` | `0.2038736` / `4.905` | $1/K$ e $K = mgl = 4{,}905\;\text{V}$ |
| **Equilíbrio** | `Ganho_Sinal_s` | `Gain` | `-1` (base) ou `+1` (topo) | $s = -1$ (base) / $s = +1$ (topo) |
| **Giroscópio** | `Gyro_Ganho` | `Gain` | `1.005` ($+0{,}5\%$) | $1 + \varepsilon_g = 1{,}03$ ($+3\%$ pior caso) |
| **Giroscópio** | `Gyro_Vies` | `SCADA Input` | `def_value = 0.0087266` rad/s | $b_g = 0{,}5^\circ/\text{s} = 0{,}008727\;\text{rad/s}$ |
| **Giroscópio** | `Gyro_LPF_Banda` | `Gain` | `628.3185` rad/s ($100\;\text{Hz}$) | $1/\tau_g = 1/0{,}0048 = 208{,}33\;\text{rad/s}$ ($42\;\text{Hz}$) |
| **Giroscópio** | `Gyro_LPF_Integ` | `Integrator` | limites `[-8.7266, 8.7266]` | Fundo de escala $\pm 500^\circ/\text{s}$ |
| **Giroscópio** | `Gyro_Atraso_Banda` | `Gain` | `1000` rad/s ($\tau_d = 1\;\text{ms}$) | $2/T_s = 400\;\text{rad/s}$ ($\tau_d = 2{,}5\;\text{ms}$ a $200\;\text{Hz}$) |
| **Acelerômetro** | `Acc_Ganho_r` | `Gain` | `0.1` m | Distância ao pivô $r = 0{,}10\;\text{m}$ |
| **Acelerômetro** | `Acc_Ganho_grav` | `Gain` | `-2` ($-1/J$) | Converte torque gravitacional em $-s\,g\sin x$ |
| **Acelerômetro** | `Acc_Ganho` | `Gain` | `1.005` ($+0{,}5\%$) | $1 + \varepsilon_a = 1{,}03$ ($+3\%$ pior caso) |
| **Acelerômetro** | `Acc_Offset` | `SCADA Input` | `def_value = 0.3924` $\text{m/s}^2$ | $o_a = 5\;\text{mg} = 0{,}04905\;\text{m/s}^2$ |
| **Acelerômetro** | `Acc_LPF_Banda` | `Gain` | `628.3185` rad/s ($100\;\text{Hz}$) | $1/\tau_a = 1/0{,}0049 = 204{,}08\;\text{rad/s}$ ($44\;\text{Hz}$) |
| **Acelerômetro** | `Acc_LPF_Integ` | `Integrator` | limites `[-19.62, 19.62]` | Fundo de escala $\pm 2\,g$ |
| **Acelerômetro** | `Acc_Atraso_Banda` | `Gain` | `1000` rad/s ($\tau_d = 1\;\text{ms}$) | $2/T_s = 400\;\text{rad/s}$ ($\tau_d = 2{,}5\;\text{ms}$ a $200\;\text{Hz}$) |
| **Acelerômetro** | `Acc_Ganho_Incl` | `Gain` | `-0.101937` $\text{s}^2/\text{m}$ | $-1/g = -1/9{,}81\;\text{s}^2/\text{m}$ |
| **Fusão** | `CF_Banda` | `Gain` | `3.141593` rad/s ($0{,}5\;\text{Hz}$) | $\omega_c = 1/\tau_c = 2{,}0\;\text{rad/s}$ ($\tau_c = 0{,}5\;\text{s}$) |

> **Nota de correspondência:** Na coluna *Parâmetro no `.tse`* constam os valores gravados no arquivo `modelo.tse` anexo; na coluna *Valor Nominal Datasheet / Relatório* constam os parâmetros exatos das Tabelas 2 e 4 do relatório da Entrega 03 ($\tau_c = 0{,}5\;\text{s} \Rightarrow \omega_c = 2{,}0\;\text{rad/s}$, DLPF $42/44\;\text{Hz}$, $b_g = 0{,}008727\;\text{rad/s}$ e $o_a = 0{,}04905\;\text{m/s}^2$).

---

## 4. Expressão dos Elementos Não Lineares e Equações de Medição

### 4.1 Planta Elétrica Não Linear

$$
v_g(v_C) = v_C + s \cdot K \cdot \sin\!\left(\frac{v_C}{K}\right), \qquad K = 4{,}905\;\text{V}
$$

### 4.2 Modelo de Medição do Giroscópio e do Acelerômetro

* **Giroscópio (com fator de escala, *bias*, DLPF e atraso):**
  

  $$
  \omega_{\text{bruto}}(t) = (1 + \varepsilon_g)\,\omega(t) + b_g, \qquad \omega_{\text{real}}(s) = \frac{1}{(\tau_g s + 1)(\tau_{dg} s + 1)}\,\omega_{\text{bruto}}(s)
  $$

* **Força específica tangencial no acelerômetro a distância $r$ do pivô:**
  

  $$
  f_t(t) = r\,\alpha(t) - s\,g\sin x(t), \qquad \alpha(t) = \frac{v_L(t)}{J} = 2\,v_L(t)
  $$

* **Acelerômetro e ângulo estático aproximado para pequenos desvios:**
  

  $$
  a_t(s) = \frac{1}{(\tau_a s + 1)(\tau_{da} s + 1)}\Bigl[(1 + \varepsilon_a)\,f_t(s) + o_a\Bigr], \qquad \theta_{\text{acel}}(t) = -\frac{1}{g}\,a_t(t)
  $$

  
  *(Na formulação completa para grandes ângulos, $\theta_{\text{acel}} = \operatorname{atan2}(-a_t, a_r)$ com $f_r = g\cos\theta - r\omega^2$; próximo aos equilíbrios, $-a_t/g$ reproduz a inclinação linearizada com sinal ajustado ao referencial).*

### 4.3 Filtro Complementar Contínuo

$$
\frac{d\hat{\theta}_{\text{real}}(t)}{dt} = \omega_{\text{real}}(t) + \omega_c\Bigl(\theta_{\text{acel}}(t) - \hat{\theta}_{\text{real}}(t)\Bigr), \qquad \omega_c = \frac{1}{\tau_c}
$$

No domínio de Laplace ($\tau_c = 1/\omega_c$):

$$
\hat{\theta}_{\text{real}}(s) = \frac{1}{\tau_c s + 1}\,\theta_{\text{acel}}(s) + \frac{\tau_c s}{\tau_c s + 1}\,\frac{\omega_{\text{real}}(s)}{s}
$$

---

## 5. Como Executar Cada Ensaio

### 5.1 Procedimento Geral no TyphoonSim / HIL SCADA

1. Abra o **TyphoonSim 2026.4** e carregue `modelo.tse` (*File* $\rightarrow$ *Open*).
2. Confira os blocos do caminho real (`Gyro_*`, `Acc_*` e `CF_*`) e ajuste os ganhos conforme a **Tabela de Parâmetros** (valores do `.tse` ou valores nominais da Tabela 2 do relatório).
3. Configure os parâmetros específicos do ensaio (`Ganho_Sinal_s`, `initial_voltage` de `Mola_Gravitacional_C`, tempos de `Pulso_On`/`Pulso_Off` e `simulation_time`).
4. Clique em **Compile** e abra o painel SCADA (`scada_3.cus`).
5. No **Capture/Scope**, ajuste `time_interval = T` (`sample_rate = 2000.0` Hz) para registrar simultaneamente:
   * **Viewport 1 (Ângulo):** `Probe_Theta_Ideal` e `Probe_Theta_Real` (além de `Probe_Theta_Acel` na lista de canais).
   * **Viewport 2 (Velocidade angular):** `Probe_Omega_Ideal` e `Probe_Omega_Real`.
6. Inicie a simulação (**Run**), ajuste `Torque Manual (N.m)`, `Acc Offset (m/s²)` e `Gyro Viés (rad/s)` no painel SCADA conforme o ensaio, dispare a captura e exporte os dados em CSV.

### 5.2 Ensaios de Comparação Ideal $\times$ Real em Malha Aberta (R4)

| Ensaio | `Ganho_Sinal_s` | `initial_voltage` em `C` \[V\] | `Torque_Manual` \[N·m\] | `Pulso_On` / `Pulso_Off` (`step_time`) | Duração $T$ \[s\] | Resultado Esperado (Medição Real) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Degrau na base** | `-1` | `0` | `2.5` | `1000` / `1000.5` (off) | `120` (ou `30`) | $\delta_{\text{final}} = 0{,}5433\;\text{rad}$ (vs. $0{,}5347$ ideal); pico $1{,}106\;\text{rad}$; atraso $\approx 6{,}8\;\text{ms}$ |
| **Condição inicial na base** ($\delta_0 = 0{,}30\;\text{rad}$) | `-1` | `1.4715` | `0` | `1000` / `1000.5` (off) | `30` (ou `12`) | Período $2{,}010\;\text{s}$; erro médio de regime $\approx 0{,}0098\;\text{rad}$; atraso $\approx 6{,}7\;\text{ms}$ |
| **Pulso na base** ($1{,}0\;\text{N}\cdot\text{m}$, $0{,}5\;\text{s}$) | `-1` | `0` | `0` | `0` / `0.5` (on) | `30` (ou `12`) | Pico de $\delta = 0{,}288\;\text{rad}$ em $t = 0{,}735\;\text{s}$; erro médio de regime $\approx 0{,}0085\;\text{rad}$ |
| **Queda livre no topo** ($\theta_0 = 0{,}05\;\text{rad}$) | `+1` | `0.24525` | `0` | `1000` / `1000.5` (off) | `1.5` | $\theta_{\text{real}}(0) = 0{,}0452\;\text{rad}$; atinge $\theta = 1\;\text{rad}$ em $t = 1{,}205\;\text{s}$ |

> **Nota:** No arquivo `modelo.tse` salvo, `Mola_Gravitacional_C` está com `initial_voltage = "0.0981"` V ($\delta_0 = 0{,}02\;\text{rad}$). Para reproduzir exatamente os ensaios da tabela acima, altere `initial_voltage` para o valor indicado na 3ª coluna antes de compilar.

### 5.3 Ensaios de Contribuição Isolada e Exacerbação Paramétrica (R5)

Todos os testes abaixo partem da **condição inicial na base** ($\delta_0 = 0{,}30\;\text{rad} \Rightarrow$ `initial_voltage = 1.4715` V, `Ganho_Sinal_s = -1`, `Torque_Manual = 0`, `Pulso` desligado, $T = 12\;\text{s}$):

1. **Linha de base limpa (todas as não idealidades desligadas):**
   * Ajuste `Gyro_Ganho = 1.0`, `Gyro_Vies = 0`, `Acc_Ganho = 1.0`, `Acc_Offset = 0`, `Acc_Ganho_r = 0` e bandas dos filtros/atrasos elevadas (ex.: `10000`). O erro entre `Probe_Theta_Real` e `Probe_Theta_Ideal` deve ser $\approx 0{,}0000\;\text{rad}$.
2. **Isolamento de cada característica:**
   * A partir da linha de base limpa, habilite **uma característica por vez** nos valores nominais da Tabela 2 ($\varepsilon_g = \varepsilon_a = 0{,}03$; $b_g = 0{,}008727\;\text{rad/s}$; $o_a = 0{,}04905\;\text{m/s}^2$; $\tau_{g,a} = 4{,}8/4{,}9\;\text{ms}$; $r = 0{,}10\;\text{m}$) e registre o erro máximo de $\delta$ e $\omega$.
3. **Exacerbação em 4 níveis (mantendo as demais desligadas):**

| Característica Exacerbada | Bloco(s) Alterado(s) | Nível 1 | Nível 2 | Nível 3 | Nível 4 | Comportamento Esperado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Filtro interno (DLPF)** | `Gyro_LPF_Banda` e `Acc_LPF_Banda` ($1/\tau_f$) | `208.3` ($4{,}8\;\text{ms}$) | `53.76` ($18{,}6\;\text{ms}$) | `20.0` ($50\;\text{ms}$) | `5.0` ($200\;\text{ms}$) | Aumento de defasagem e queda de amplitude ($1{,}44\%$ a $51{,}59\%$ de $\delta$) |
| **Offset do acelerômetro** | `Acc_Offset` ($o_a$ em $\text{m/s}^2$) | `0.04905` ($5\;\text{mg}$) | `0.4905` ($50\;\text{mg}$) | `1.962` ($200\;\text{mg}$) | `9.81` ($1000\;\text{mg}$) | Deslocamento estático $\approx \arctan(o_a/g)$ ($0{,}005\;\text{rad}$ até $0{,}790\;\text{rad}$) |
| **Bias do giroscópio** | `Gyro_Vies` ($b_g$ em $\text{rad/s}$) | `0.008727` ($0{,}5^\circ/\text{s}$) | `0.087266` ($5^\circ/\text{s}$) | `0.349066` ($20^\circ/\text{s}$) | `1.745329` ($100^\circ/\text{s}$) | Deslocamento proporcional a $b_g \cdot \tau_c$ ($0{,}0044\;\text{rad}$ até $0{,}8727\;\text{rad}$) |
| **Distância ao pivô** | `Acc_Ganho_r` ($r$ em $\text{m}$) | `0.1` | `0.5` | `1.0` | `2.0` | Atenuação e inversão de fase ($5{,}28\%$ até $105{,}11\%$ de $\delta$) |