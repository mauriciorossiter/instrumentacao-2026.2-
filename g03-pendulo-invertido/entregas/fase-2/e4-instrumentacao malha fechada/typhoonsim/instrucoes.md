# Instruções de Simulação no TyphoonSim — Fase 2, Entrega 04

**Sistema:** Pêndulo Invertido em Malha Fechada no Equilíbrio Superior (Topo, $\theta = 0$) com Instrumentação Inercial Real (IMU MEMS)
**Arquivos de referência:** `modelo.tse` (esquema TyphoonSim) e `scada.cus` (painel SCADA)
**Versão do ambiente:** TyphoonSim / Typhoon HIL Control Center `2026.4` (dispositivo virtual `HIL404`, método `exact`, solver `DAE`/`BDF`, passo máximo $100\,\mu\text{s}$, `rel_tol = 1e-6`, `abs_tol = 1e-9`)

---

## 1. Especificação de Desempenho e Estrutura de Controle

O objetivo da malha fechada é estabilizar o pêndulo invertido em torno da vertical superior ($\theta = 0\;\text{rad}$) e rastrear pequenas referências angulares ($r = 0{,}10\;\text{rad}$) rejeitando perturbações externas de torque.

| Critério de Desempenho (sobre a grandeza real da planta) | Limite Especificado | Justificativa |
| :--- | :---: | :--- |
| **Erro estacionário** $\vert\theta - r\vert$ | $\le 0{,}01\;\text{rad}$ | Incerteza máxima admitida para $\theta$ ($K \cdot 0{,}01 = 0{,}049\;\text{N}\cdot\text{m}$, $1\%$ de $mgl$) |
| **Tempo de acomodação ($2\%$)**, degrau $r = 0{,}1\;\text{rad}$ | $\le 1{,}5\;\text{s}$ | $\approx 5$ constantes de tempo de queda livre ($1/p_+ = 0{,}32\;\text{s}$) |
| **Sobressinal** $M_p$ | $\le 10\%$ | Excursão extra máxima $\le 0{,}01\;\text{rad}$ |
| **Esforço máximo de controle** $\vert u \vert$ | $\le 2{,}45\;\text{N}\cdot\text{m}$ | Metade do limite físico do atuador ($\pm 4{,}905\;\text{N}\cdot\text{m}$), preservando folga para perturbações |
| **Ruído do esforço** ($u_{\text{RMS}}$ em regime) | $\le 0{,}02\;\text{N}\cdot\text{m}$ | $0{,}4\%$ de $mgl$; evita aquecimento e desgaste mecânico |
| **Perturbação em degrau** $d = 0{,}5\;\text{N}\cdot\text{m}$: desvio máximo | $\le 0{,}03\;\text{rad}$ | Empurrão típico equivalente a $\approx 10\%$ de $mgl$ |
| **Retorno após perturbação** ($\vert\Delta\theta\vert \le 0{,}005\;\text{rad}$) | $\le 2{,}0\;\text{s}$ | Ação integral zera o erro estático após empurrões constantes |
| **Margem de fase / Margem de atraso** | $\ge 45^\circ$ / $\ge 30\;\text{ms}$ | $\approx 4\times$ o atraso nominal do instrumento ($7{,}3\;\text{ms}$) |

---

## 2. Topologia do Circuito, Instrumentação e Controlador (`modelo-2.tse`)

O diagrama `modelo-2.tse` é construído integralmente com blocos nativos da biblioteca `core` e está organizado em **quatro subsistemas acoplados**:

### 2.1 Planta Elétrica Equivalente RLC e Perturbação Externa
* **Malha série RLC:** `Fonte_Torque_u` $\rightarrow$ `Amortecimento_R_b` ($0{,}05\;\Omega$) $\rightarrow$ `Velocidade_Angular_i` ($i = \omega$) $\rightarrow$ `Mola_Gravitacional_C` ($0{,}2038736\;\text{F}$) $\rightarrow$ `Inercia_L_J` ($0{,}5\;\text{H}$) $\rightarrow$ `Fonte_Correcao_vg` $\rightarrow$ `Fonte_Disturbio_d`, fechando a malha no terminal `n_node` de `Fonte_Torque_u`.
* **Torque de controle e excitação (`Soma_Torque`, `signs = "4"`):** soma `Pulso_On`, `Pulso_Off`, `Torque_Manual` (`SCADA Input`) e o sinal de torque do atuador (`Probe_Torque_Controle`).
* **Perturbação externa (`Fonte_Disturbio_d`):** acionada por `Soma_Pert` (`"++"`), que soma `Perturbacao` (`SCADA Input`, em N·m) e `Pert_Degrau` (`core/Step`), monitorada em `Probe_Perturbacao`.
* **Seleção do equilíbrio superior:** o bloco `Ganho_Sinal_s` deve ser configurado em **`+1`** para operar no **topo** ($\theta = 0$), tornando $v_g(\theta) = K(\theta + \sin\theta)$ (equilíbrio instável com $p_+ = +3{,}082\;\text{s}^{-1}$ e $p_- = -3{,}182\;\text{s}^{-1}$). *(Nota: no arquivo `.tse` salvo originalmente, `Ganho_Sinal_s` está em `-1` — ajuste-o para `+1` antes de executar os ensaios de controle no topo).*

### 2.2 Instrumentação Ideal e Real (IMU MEMS + Filtro Complementar)
* **Caminho Ideal:**
  * $\omega_{\text{ideal}}$ (`Probe_Omega_Ideal`): saída direta de `Velocidade_Angular_i`.
  * $\theta_{\text{ideal}}$ (`Probe_Theta_Ideal`): saída de `Medidor_Vc` multiplicada por `Ganho_Inv_K` ($1/K = 0{,}2038736$).
* **Caminho Real (IMU):**
  * **Giroscópio:** `Gyro_Ganho` ($1+\varepsilon_g$) $\rightarrow$ `Gyro_Soma_Vies` (+ `Gyro_Vies`) $\rightarrow$ filtro DLPF de 1ª ordem (`Gyro_LPF_Erro`, `Gyro_LPF_Banda`, `Gyro_LPF_Integ` saturado em $\pm 8{,}7266\;\text{rad/s}$) $\rightarrow$ atraso de amostragem (`Gyro_Atraso_Erro`, `Gyro_Atraso_Banda`, `Gyro_Atraso_Integ`) $\rightarrow$ `Probe_Omega_Real` ($\omega_m$).
  * **Acelerômetro:** aceleração específica tangencial $f_t = r\alpha - s g\sin\theta$ formada em `Acc_Soma_ft` a partir de `Medidor_VL` $\rightarrow$ `Ganho_Inv_L` ($2$) $\rightarrow$ `Acc_Ganho_r` ($r=0{,}1\;\text{m}$) e de `Ganho_Sinal_s` $\rightarrow$ `Acc_Ganho_grav` ($-2$); passa por `Acc_Ganho` ($1+\varepsilon_a$), `Acc_Soma_Offset` (+ `Acc_Offset`), filtro DLPF (`Acc_LPF_*`, saturado em $\pm 19{,}62\;\text{m/s}^2$), atraso (`Acc_Atraso_*`) e `Acc_Ganho_Incl` ($-1/g = -0{,}101937$) $\rightarrow$ `Probe_Theta_Acel` ($\theta_{\text{acel}}$).
  * **Filtro Complementar:** `CF_Erro` ($\theta_{\text{acel}} - \hat{\theta}_m$) $\rightarrow$ `CF_Banda` ($\omega_c = 1/\tau_c$) $\rightarrow$ `CF_Soma` (+ $\omega_m$) $\rightarrow$ `CF_Integ` $\rightarrow$ `Probe_Theta_Real` ($\theta_m$).

### 2.3 Chaveamento de Realimentação e Lei de Controle (I-PD / PID-2DOF + Atuador)
* **Chaveamento Ideal vs. Real:**
  * Velocidade selecionada ($\omega_m$): `Soma_SelW = Chave_W_Ideal * Probe_Omega_Ideal + Chave_W_Real * Probe_Omega_Real`.
  * Ângulo selecionado ($\theta_m$): `Soma_SelTh = Chave_Th_Ideal * Probe_Theta_Ideal + Chave_Th_Real * Probe_Theta_Real`.
  * Para **medição ideal**: `Chave_W_Ideal = 1`, `Chave_Th_Ideal = 1`, `Chave_W_Real = 0`, `Chave_Th_Real = 0`.
  * Para **medição real**: `Chave_W_Ideal = 0`, `Chave_Th_Ideal = 0`, `Chave_W_Real = 1`, `Chave_Th_Real = 1`.
* **Referência (`Soma_Ref`):** soma `Referencia` (`SCADA Input`) e `Ref_Degrau` (`core/Step`), monitorada em `Probe_Referencia`.
* **Estrutura Geral do Controlador (`Soma_u`, `signs = "4"`):**
  O diagrama implementa um controlador PID de dois graus de liberdade (2-DOF), que se reduz exatamente ao **I-PD** do relatório quando o peso proporcional na referência é nulo ($\beta = 0$):
  $$
  u(t) = K_i \int_0^t \bigl(r(\tau) - \theta_m(\tau)\bigr)\,d\tau + \beta K_p\,r(t) - K_p\,\theta_m(t) - K_d\,\omega_m(t)
  $$
  * Ramo integral: `Soma_erro` ($r - \theta_m$) $\rightarrow$ `Ganho_Ki` $\rightarrow$ `Integ_I` (saturado em $\pm 4{,}905\;\text{N}\cdot\text{m}$ contra *windup*).
  * Ramo proporcional na medição: `Ganho_neg_Kp` ($-K_p$).
  * Ramo derivativo na medição de velocidade: `Ganho_neg_Kd` ($-K_d$).
  * Ramo proporcional direto na referência: `Ganho_beta_Kp` ($\beta K_p$; usar `0` para I-PD puro).
* **Habilitação da Malha e Dinâmica do Atuador:**
  * `Chave_Controle`: ganho de habilitação da malha fechada (`1` = malha fechada ativa; `0` = malha aberta).
  * Dinâmica rápida do atuador (`Atuador_Erro` $\rightarrow$ `Atuador_Banda = 3000` $\text{rad/s}$ $\rightarrow$ `Atuador_Integ` saturado em $\pm 4{,}905\;\text{N}\cdot\text{m}$), entregando o torque aplicado em `Probe_Torque_Controle`.

---

## 3. Parametrização: Sintonia I-PD (Relatório) vs. Configuração Salva no `.tse`

A tabela abaixo contrasta os parâmetros de sintonia analítica do **Relatório E04** (alocação de polos em $-10$ e $-4 \pm j3\;\text{s}^{-1}$) com os valores atualmente gravados no arquivo `modelo-2.tse`:

| Subsistema | Bloco no `.tse` | Parâmetro | Valor no Relatório (Sintonia E04) | Valor Salvo no `modelo-2.tse` |
| :--- | :--- | :--- | :---: | :---: |
| **Planta (Topo)** | `Ganho_Sinal_s` | `gain` | **`+1`** (equilíbrio superior) | `-1` *(alterar para `+1`)* |
| **Planta (C.I.)** | `Mola_Gravitacional_C` | `initial_voltage` | `0.0` V ($\theta_0 = 0$) | `0.0981` V ($\theta_0 = 0{,}02\;\text{rad}$) |
| **Controlador** | `Chave_Controle` | `gain` | **`1`** (malha fechada ligada) | `0` *(alterar para `1`)* |
| **Controlador** | `Ganho_neg_Kp` | `gain` | **`-57.405`** ($K_p = 57{,}405$) | `-27.4` |
| **Controlador** | `Ganho_neg_Kd` | `gain` | **`-8.95`** ($K_d = 8{,}95$) | `-5.2` |
| **Controlador** | `Ganho_Ki` | `gain` | **`125`** ($K_i = 125$) | `31.25` |
| **Controlador** | `Ganho_beta_Kp` | `gain` | **`0`** (I-PD puro, $\beta = 0$) | `13.7` ($\beta = 0{,}5$) |
| **IMU (Giro)** | `Gyro_Ganho` / `Gyro_Vies` | `gain` / `def_value` | `1.03` / `0.008727` rad/s ($0{,}5^\circ/\text{s}$) | `1.005` / `0.0087266` rad/s |
| **IMU (Acel)** | `Acc_Ganho` / `Acc_Offset` | `gain` / `def_value` | `1.03` / `-0.04905` m/s² ($-5\;\text{mg}$) | `1.005` / `0.3924` m/s² |
| **Filtro Comp.** | `CF_Banda` | `gain` ($\omega_c = 1/\tau_c$) | **`2.0`** ($\tau_c = 0{,}5\;\text{s}$) | `3.141593` ($\tau_c = 0{,}318\;\text{s}$) |

> **Observação importante:** Para reproduzir exatamente as métricas e curvas das **Tabelas 2, 3, 4 e 6 do Relatório E04**, configure os ganhos da coluna **"Valor no Relatório (Sintonia E04)"** no `modelo-2.tse` antes de compilar.

---

## 4. Equações Analíticas de Previsão em Malha Fechada

1. **Equação característica linearizada no topo ($G(s) = \frac{1}{J s^2 + b s - K}$):**
   $$
   J s^3 + (b + K_d)s^2 + (K_p - K)s + K_i = 0 \implies s^3 + 18s^2 + 105s + 250 = (s + 10)(s^2 + 8s + 25) = 0
   $$
   Polos de malha fechada em $s = -10\;\text{s}^{-1}$ e $s = -4 \pm j3\;\text{s}^{-1}$ ($\omega_n = 5\;\text{rad/s}$, $\zeta = 0{,}8$).

2. **Margem de fase com atraso adicional $\tau_d$:**
   $$
   MF(\tau_d) = 69{,}6^\circ - \omega_c \cdot (\tau_d + 7{,}3\;\text{ms}) \cdot \frac{180^\circ}{\pi}, \qquad \omega_c = 17{,}7\;\text{rad/s}
   $$
   A margem de atraso nominal sem $\tau_d$ é $68{,}5\;\text{ms}$; com o atraso intrínseco da IMU ($7{,}3\;\text{ms}$), resta $61{,}2\;\text{ms}$ de margem até a instabilidade ($\tau_d \approx 61\;\text{ms}$).

3. **Erro estacionário da planta real ($e_{ss} = r - \theta_{\text{planta}}$):**
   Como o integrador zera $r - \theta_m$, o erro estático do sensor transfere-se integralmente para a posição física do pêndulo:
   $$
   \vert e_{ss} \vert = \left\vert \frac{o_a}{g} \right\vert + \vert b_g \vert \cdot \tau_c
   $$
   No caso nominal ($o_a = -5\;\text{mg} \Rightarrow 0{,}0050\;\text{rad}$ e $b_g = 0{,}5^\circ/\text{s} = 0{,}008727\;\text{rad/s}$ com $\tau_c = 0{,}5\;\text{s} \Rightarrow 0{,}0044\;\text{rad}$), tem-se $\vert e_{ss}\vert = 0{,}0094\;\text{rad}$ (a $0{,}6\;\text{mrad}$ do limite de $0{,}01\;\text{rad}$).

4. **Ação de Projeto — Estimador de *Bias* no Filtro Complementar (R5):**
   Adiciona-se um integrador realimentando a inovação $e_{\text{inov}} = \theta_{\text{acel}} - \hat{\theta}_m$:
   $$
   \dot{\hat{\theta}}_m = (\omega_m - \hat{b}_g) + \frac{1}{\tau_c}(\theta_{\text{acel}} - \hat{\theta}_m), \qquad \dot{\hat{b}}_g = -k_b(\theta_{\text{acel}} - \hat{\theta}_m)
   $$
   Com $\tau_c = 0{,}5\;\text{s}$ e $k_b = 1{,}0\;\text{s}^{-2}$, os polos do observador ficam criticamente amortecidos em $(s + 1)^2 = 0$, anulando $b_g\cdot\tau_c$ em regime e reduzindo $\vert e_{ss}\vert$ para $0{,}0051\;\text{rad}$ mesmo sob deriva térmica de até $b_g = 20^\circ/\text{s}$.

---

## 5. Passo a Passo para Execução dos Ensaios no TyphoonSim

### 5.1 Preparação Inicial do Esquema e do SCADA (`scada_4.cus`)
1. Abra o **TyphoonSim 2026.4** e carregue `modelo-2.tse`.
2. Ajuste a planta e o controlador para a sintonia nominal do Relatório E04:
   * `Ganho_Sinal_s = +1`, `Mola_Gravitacional_C.initial_voltage = 0`, `Chave_Controle = 1`.
   * `Ganho_neg_Kp = -57.405`, `Ganho_neg_Kd = -8.95`, `Ganho_Ki = 125`, `Ganho_beta_Kp = 0`, `CF_Banda = 2.0`.
   * Ajuste `simulation_time = 14` s em *Model Settings*.
3. Para selecionar **Medição Ideal** vs. **Medição Real**:
   * **Ideal:** `Chave_W_Ideal = 1`, `Chave_Th_Ideal = 1`, `Chave_W_Real = 0`, `Chave_Th_Real = 0`.
   * **Real:** `Chave_W_Ideal = 0`, `Chave_Th_Ideal = 0`, `Chave_W_Real = 1`, `Chave_Th_Real = 1` (com `Gyro_Ganho = 1.03`, `Acc_Ganho = 1.03`, `Gyro_Vies = 0.008727` rad/s e `Acc_Offset = -0.04905` m/s²).
4. Clique em **Compile**, carregue o painel `scada_4.cus` e configure o widget **Capture/Scope** com `time_interval = 14.0` s e `sample_rate = 2000.0` Hz, monitorando:
   * **Ângulos:** `Probe_Referencia`, `Probe_Theta_Ideal` (ângulo real da planta) e `Probe_Theta_Real` (ângulo medido).
   * **Velocidades:** `Probe_Omega_Ideal` e `Probe_Omega_Real`.
   * **Esforço e perturbação:** `Probe_Torque_Controle` ($u$) e `Probe_Perturbacao` ($d$).

### 5.2 Tabela de Configuração dos Ensaios Principais (R2 e R3)

Os primeiros $6\;\text{s}$ destinam-se à acomodação inicial do filtro complementar; os eventos são disparados em $t = 6\;\text{s}$:

| Ensaio | Referência (`Ref_Degrau` / `Referencia`) | Perturbação (`Pert_Degrau` / `Perturbacao`) | Resultado Esperado (Planta Real com IMU Nominal) |
| :--- | :--- | :--- | :--- |
| **1. Degrau de referência** | `Ref_Degrau`: `step_time = 6`, `final_value = 0.1` (`Referencia = 0`) | `0` em ambos | Medida vai a $0{,}1000\;\text{rad}$; planta acomoda em $0{,}0906\;\text{rad}$ ($e_{ss} = 0{,}0094\;\text{rad}$, $t_s = 1{,}01\;\text{s}$, $M_p = 0{,}6\%$, $u_{\text{máx}} = 0{,}602\;\text{N}\cdot\text{m}$, $u_{\text{RMS}} = 0{,}0073\;\text{N}\cdot\text{m}$) |
| **2. Perturbação em degrau** | `0` em ambos | `Pert_Degrau`: `step_time = 6`, `final_value = 0.5` (`Perturbacao = 0`) | Desvio máximo de $0{,}0078\;\text{rad}$; retorno a $\le 0{,}005\;\text{rad}$ em $0{,}53\;\text{s}$; $u_{\text{máx}} = 0{,}622\;\text{N}\cdot\text{m}$ |
| **3. Pulso de perturbação** | `0` em ambos | `Pert_Degrau`: `step_time = 6`, `final_value = 1.0` + pulso de retorno `-1.0` em `6.5` s | Desvio máximo de $0{,}0156\;\text{rad}$; retorno em $1{,}18\;\text{s}$; $u_{\text{máx}} = 1{,}289\;\text{N}\cdot\text{m}$ |

> **Dica para o Ensaio 3 (Pulso de $1{,}0\;\text{N}\cdot\text{m}$ por $0{,}5\;\text{s}$):** Adicione um segundo bloco `core/Step` (`final_value = -1.0`, `step_time = 6.5`) conectado a `Soma_Pert` (alterando `signs = "3"`), ou aplique o pulso via `Pulso_On` (`step_time = 6.0`, `final_value = 1.0`) e `Pulso_Off` (`step_time = 6.5`, `final_value = -1.0`).

### 5.3 Varredura de Intensidade das Características (Mapa de Desempenho — R4)
Mantendo o **Ensaio 1** (degrau $r = 0{,}10\;\text{rad}$ em $t = 6\;\text{s}$) e o **Ensaio 2** ($d = 0{,}5\;\text{N}\cdot\text{m}$), altere **uma característica por vez** mantendo as demais no nominal:

| Característica Variada | Bloco(s) Alterado(s) no `.tse` / SCADA | Níveis de Teste | Limiar de Violação dos Critérios R1 |
| :--- | :--- | :--- | :--- |
| **Atraso adicional** $\tau_d$ | Inserir `core/Transport Delay` na saída de `Probe_Theta_Real` e `Probe_Omega_Real` | `0`, `20`, `40`, `60` ms | $u_{\text{RMS}}$ viola em **$56\;\text{ms}$**; $t_s$ viola em **$58\;\text{ms}$**; $M_p$ e desvio em **$64\;\text{ms}$** |
| **Offset do acelerômetro** $o_a$ | `Acc_Offset` (`SCADA Input` ou `def_value`) | `-0.04905` ($5\;\text{mg}$), `-0.0981` ($10\;\text{mg}$), `-0.4905` ($50\;\text{mg}$), `-1.962` ($200\;\text{mg}$) $\text{m/s}^2$ | Erro estacionário $e_{ss}$ viola a partir de **$6{,}0\;\text{mg}$** ($0{,}0589\;\text{m/s}^2$) |
| **Bias do giroscópio** $b_g$ | `Gyro_Vies` (`SCADA Input` ou `def_value`) | `0.008727` ($0{,}5^\circ/\text{s}$), `0.01745` ($1^\circ/\text{s}$), `0.08727` ($5^\circ/\text{s}$), `0.34907` ($20^\circ/\text{s}$) $\text{rad/s}$ | Erro estacionário $e_{ss}$ viola a partir de **$0{,}6^\circ/\text{s}$** ($0{,}0105\;\text{rad/s}$) |
| **Densidade de ruído** | Multiplicador de ganho nos blocos `Random Source` + `Low-Pass Filter` de ruído | `1x`, `10x`, `30x`, `100x` nominal | $u_{\text{RMS}}$ viola entre **$2\times$ e $5\times$**; $e_{ss}$ e $t_s$ violam em **$5\times$** |

### 5.4 Implementação e Teste do Estimador de *Bias* (Ação de Projeto — R5)
Para testar a compensação ativa de *bias* da **Tabela 6** do relatório:
1. No subsistema do Filtro Complementar (`CF_Erro`, `CF_Banda`, `CF_Soma`, `CF_Integ`), adicione um ramo paralelo conectado à saída de `CF_Erro` ($\theta_{\text{acel}} - \hat{\theta}_m$):
   * Um bloco `core/Gain` (`Ganho_kb`, `gain = -1.0` para $k_b = 1\;\text{s}^{-2}$).
   * Um bloco `core/Integrator` (`Integ_Bias_Est`, `init_value = 0`), cuja saída é $\hat{b}_g$.
2. Conecte a saída de `Integ_Bias_Est` a uma entrada negativa (`"-"`) adicional em `CF_Soma` (alterando `signs = "++-"`) para formar $(\omega_m - \hat{b}_g) + \omega_c(\theta_{\text{acel}} - \hat{\theta}_m)$.
3. Repita o degrau $r = 0{,}10\;\text{rad}$ em $t = 6\;\text{s}$ para `Gyro_Vies` igual a `0.008727` ($0{,}5^\circ/\text{s}$), `0.08727` ($5^\circ/\text{s}$) e `0.34907` ($20^\circ/\text{s}$):
   * **Resultado esperado:** $e_{ss}$ cai de $0{,}0094\;\text{rad}$ (ou $0{,}1796\;\text{rad}$ em $20^\circ/\text{s}$) para **$0{,}0051\;\text{rad}$** em todos os casos, com $t_s \approx 0{,}99\text{--}1{,}12\;\text{s}$ e $u_{\text{RMS}} \approx 0{,}0077\text{--}0{,}0078\;\text{N}\cdot\text{m}$.