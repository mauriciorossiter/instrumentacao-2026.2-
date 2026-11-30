# Instruções de Simulação no TyphoonSim — Fase 2, Entrega 02
**Sistema:** Pêndulo Invertido (Equivalente Elétrico RLC Não Linear)  
**Arquivos de referência:** `modelo.tse` e `scada.cus`  
**Versão do ambiente:** TyphoonSim / Typhoon HIL Control Center `2026.4` (dispositivo virtual `HIL404`, método `exact`, solver `DAE`/`BDF`, passo máximo $100\,\mu\text{s}$, `rel_tol = 1e-6`, `abs_tol = 1e-9`)

---

## 1. Analogia e Fatores de Escala

Adota-se a analogia **torque–tensão** (esforço–fluxo) com escalonamento unitário de esforço, fluxo e tempo:

| Domínio Mecânico | Símbolo | Domínio Elétrico | Símbolo | Fator de Escala |
| :--- | :---: | :--- | :---: | :---: |
| Torque aplicado | $u\;[\text{N}\cdot\text{m}]$ | Fonte controlada de tensão | $v_u\;[\text{V}]$ | $k_\tau = 1\;\text{V}/(\text{N}\cdot\text{m})$ |
| Velocidade angular | $\omega = \dot{x}\;[\text{rad/s}]$ | Corrente da malha série | $i\;[\text{A}]$ | $k_\omega = 1\;\text{A}/(\text{rad/s})$ |
| Desvio angular ($x = \theta$ no topo; $x = \delta = \theta - \pi$ na base) | $x\;[\text{rad}]$ | Tensão no capacitor | $v_C = K x\;[\text{V}]$ | $K = mgl = 4{,}905\;\text{V/rad}$ |
| Inércia rotacional ($J = ml^2$) | $J\;[\text{kg}\cdot\text{m}^2]$ | Indutância | $L\;[\text{H}]$ | $1\;\text{H}/(\text{kg}\cdot\text{m}^2)$ |
| Coeficiente de atrito viscoso | $b\;[\text{N}\cdot\text{m}\cdot\text{s/rad}]$ | Resistência | $R\;[\Omega]$ | $1\;\Omega/(\text{N}\cdot\text{m}\cdot\text{s/rad})$ |
| Rigidez gravitacional ($K = mgl$) | $K\;[\text{N}\cdot\text{m/rad}]$ | Capacitância | $C = 1/K\;[\text{F}]$ | $0{,}2038736\;\text{F}$ |
| Tempo | $t\;[\text{s}]$ | Tempo | $t\;[\text{s}]$ | $1:1$ |

---

## 2. Topologia do Circuito (`modelo_RLC.tse`)

O modelo é composto exclusivamente por blocos nativos da biblioteca `core` do TyphoonSim, dividido em duas partes acopladas:

### 2.1 Malha Elétrica Série (Domínio de Potência)
Malha fechada única percorrida pela corrente $i(t) = \omega(t)$:
1. **`Fonte_Torque_u` (`core/Signal Controlled Voltage Source`):** terminal positivo (`p_node`) conectado à entrada do resistor; terminal negativo (`n_node`) conectado ao terminal positivo de `Fonte_Correcao_vg`.
2. **`Amortecimento_R_b` (`core/Resistor`):** conectado em série entre `Fonte_Torque_u.p_node` e o medidor de corrente.
3. **`Velocidade_Angular_i` (`core/Current Measurement`):** conectado em série entre `Amortecimento_R_b.n_node` e o nó `J_a` (terminal positivo do capacitor), com `sig_output = True`.
4. **`Mola_Gravitacional_C` (`core/Capacitor`):** conectado entre o nó `J_a` (`p_node`) e o nó `J_b` (`n_node`). Em paralelo com este capacitor está ligado o voltímetro **`Medidor_Vc` (`core/Voltage Measurement`, `sig_output = True`)**.
5. **`Inercia_L_J` (`core/Inductor`):** conectado em série entre o nó `J_b` (`p_node`) e o terminal negativo de `Fonte_Correcao_vg` (`n_node`).
6. **`Fonte_Correcao_vg` (`core/Signal Controlled Voltage Source`):** fecha a malha série entre `Inercia_L_J.n_node` (`n_node`) e `Fonte_Torque_u.n_node` (`p_node`), injetando a tensão não linear $v_g(t)$.

Equação da malha (LKT) e do capacitor:
$$v_u(t) + v_g(t) = R\,i(t) + L\,\frac{di(t)}{dt} + v_C(t), \qquad C\,\frac{dv_C(t)}{dt} = i(t)$$

### 2.2 Malhas de Sinal (Excitação e Não Linearidade)
* **Geração do torque de entrada ($v_u$):**
  * `Pulso_On` (`core/Step`), `Pulso_Off` (`core/Step`) e `Torque_Manual` (`core/SCADA Input`) convergem no somador `Soma_Torque` (`core/Sum`, `signs = "3"`).
  * A saída de `Soma_Torque` alimenta `Fonte_Torque_u.in` e a sonda `Probe_Torque`.
* **Geração da fonte não linear ($v_g$):**
  * A saída de `Medidor_Vc` ($v_C$) ramifica-se em dois caminhos:
    1. Entra diretamente na segunda entrada do somador `Soma_Vg` (`core/Sum`, `signs = "2"`).
    2. Passa em cascata por `Ganho_Inv_K` ($1/K$) $\rightarrow$ sonda `Probe_Theta` $\rightarrow$ `Seno_Theta` (`sin`) $\rightarrow$ `Ganho_K` ($K$) $\rightarrow$ `Ganho_Sinal_s` ($s \in \{-1, +1\}$) $\rightarrow$ primeira entrada de `Soma_Vg`.
  * A saída de `Soma_Vg` alimenta `Fonte_Correcao_vg.in` e a sonda `Probe_Vg`.

---

## 3. Valores Nominais dos Elementos

Parâmetros físicos nominais do pêndulo: $m = 0{,}50\;\text{kg}$, $l = 1{,}00\;\text{m}$, $b = 0{,}05\;\text{N}\cdot\text{m}\cdot\text{s/rad}$, $g = 9{,}81\;\text{m/s}^2$.

| Bloco no `.tse` | Tipo (`core/...`) | Parâmetro | Valor Nominal |
| :--- | :--- | :--- | :--- |
| `Amortecimento_R_b` | `Resistor` | `resistance` | `0.05` $\Omega$ |
| `Mola_Gravitacional_C` | `Capacitor` | `capacitance` / `initial_voltage` | `0.2038736` F / conforme ensaio (V) |
| `Inercia_L_J` | `Inductor` | `inductance` / `initial_current` | `0.5` H / `0.0` A |
| `Ganho_Inv_K` | `Gain` | `gain` | `0.2038736` ($1/4{,}905\;\text{rad/V}$) |
| `Seno_Theta` | `Trigonometric function` | `trigonometric_fn` / `angle` | `sin` / `Radians` |
| `Ganho_K` | `Gain` | `gain` | `4.905` ($mgl\;\text{V}$) |
| `Ganho_Sinal_s` | `Gain` (`_tunable = True`) | `gain` | `-1` (base, $\theta = \pi$) ou `+1` (topo, $\theta = 0$) |
| `Torque_Manual` | `SCADA Input` | `min` / `max` / `def_value` | `-4.905` / `4.905` / `0` N·m |
| `Pulso_On` | `Step` | `step_time` / `initial_value` / `final_value` | `1000` s (desligado) / `0` / `1` |
| `Pulso_Off` | `Step` | `step_time` / `initial_value` / `final_value` | `1000.5` s (desligado) / `0` / `-1` |
| `Velocidade_Angular_i` | `Current Measurement` | `execution_rate` | `100e-6` s |
| `Medidor_Vc` | `Voltage Measurement` | `execution_rate` | `100e-6` s |

---

## 4. Expressão dos Elementos Não Lineares e Seleção de Equilíbrio

A fonte dependente `Fonte_Correcao_vg` implementa exatamente a diferença entre o torque gravitacional não linear e o termo linear do capacitor:

$$v_g(v_C) = v_C + s \cdot K \cdot \sin\!\left(\frac{v_C}{K}\right), \qquad K = mgl = 4{,}905\;\text{V}$$

Como $x = v_C / K$, tem-se:

$$v_g(x) = K\bigl(x + s\,\sin x\bigr)$$

* **Equilíbrio inferior (base, $\theta = \pi$, $x = \delta = \theta - \pi$, $s = -1$):**
  $$v_g(\delta) = K(\delta - \sin\delta) \approx \frac{K\,\delta^3}{6}$$
  Para pequenos ângulos, $v_g \approx 0$ e o capacitor passivo $C = 1/K$ fornece sozinho a rigidez restauradora ($\omega_n = 3{,}132\;\text{rad/s}$, $\zeta = 0{,}0160$).
* **Equilíbrio superior (topo, $\theta = 0$, $x = \theta$, $s = +1$):**
  $$v_g(\theta) = K(\theta + \sin\theta) \approx 2K\theta = 2v_C$$
  A fonte ativa cancela a queda $v_C$ do capacitor e injeta o termo gravitacional desestabilizante, equivalendo a uma capacitância efetiva negativa $-C$ (polos reais em $p_+ = +3{,}082\;\text{s}^{-1}$ e $p_- = -3{,}182\;\text{s}^{-1}$).

---

## 5. Como Executar Cada Ensaio

### 5.1 Procedimento Geral no TyphoonSim / HIL SCADA
1. Abra o **TyphoonSim 2026.4** e carregue `modelo_RLC.tse` (*File $\rightarrow$ Open*).
2. Ajuste no diagrama os parâmetros do ensaio desejado conforme a **Tabela de Ensaios** abaixo (`Ganho_Sinal_s`, `initial_voltage` de `Mola_Gravitacional_C`, tempos de `Pulso_On`/`Pulso_Off` e `simulation_time` em *Model Settings*).
3. Clique em **Compile** e abra o painel SCADA (`scada.cus`).
4. No widget **Capture/Scope**, configure a janela de captura (`time_interval = T`, `sample_rate = 2000.0` Hz) monitorando `Probe_Omega` ($\omega$ em rad/s), `Probe_Theta` ($x$ em rad), `Probe_Torque` ($u$ em N·m) e `Probe_Vg` ($v_g$ em V).
5. Inicie a simulação (**Run**), ajuste o campo `Torque Manual (N.m)` quando aplicável, dispare a captura e exporte os dados em CSV (`t, theta, omega`).

### 5.2 Tabela de Configuração dos Ensaios (Validação R3)

| Ensaio | `Ganho_Sinal_s` | `initial_voltage` em `C` [V] | `Torque_Manual` [N·m] | `Pulso_On` / `Pulso_Off` (`step_time`) | Duração $T$ [s] | Resultado Esperado |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Degrau na base** | `-1` | `0` | `2.5` | `1000` / `1000.5` (off) | `120` | $\delta_{ss} = 0{,}5348\;\text{rad}$, pico $1{,}101\;\text{rad}$, $t_s(2\%) \approx 78{,}25\;\text{s}$ |
| **Degrau no topo** | `+1` | `0` | `0.5` | `1000` / `1000.5` (off) | `1.5` | Queda livre; atinge $\theta = 1\;\text{rad}$ em $t \approx 1{,}00\;\text{s}$ |
| **Cond. inicial na base** ($\delta_0 = 0{,}30\;\text{rad}$) | `-1` | `1.4715` | `0` | `1000` / `1000.5` (off) | `30` | Oscilação com período $2{,}01\;\text{s}$ e envoltória $e^{-0{,}05t}$ |
| **Cond. inicial no topo** ($\theta_0 = 0{,}05\;\text{rad}$) | `+1` | `0.24525` | `0` | `1000` / `1000.5` (off) | `2` | Queda livre; atinge $\theta = 1\;\text{rad}$ em $t \approx 1{,}20\;\text{s}$ |
| **Pulso na base** ($1{,}0\;\text{N}\cdot\text{m}$, $0{,}5\;\text{s}$) | `-1` | `0` | `0` | `0` / `0.5` (on) | `30` | Pico de $\delta = 0{,}282\;\text{rad}$ ($1{,}38\;\text{V}$ em $v_C$) |
| **Pulso no topo** ($1{,}0\;\text{N}\cdot\text{m}$, $0{,}5\;\text{s}$) | `+1` | `0` | `0` | `0` / `0.5` (on) | `2` | Em $t = 2\;\text{s}$: $\theta = 5{,}65\;\text{rad}$ e $\omega = 0{,}50\;\text{rad/s}$ |
| **Fora do equilíbrio — base** ($\delta_0 = 2{,}0\;\text{rad}$) | `-1` | `9.81` | `0` | `1000` / `1000.5` (off) | `30` | Período não linear $2{,}154\;\text{s}$ (vs. $2{,}006\;\text{s}$ linear) |
| **Fora do equilíbrio — topo** ($\theta_0 = 1{,}0\;\text{rad}$) | `+1` | `4.905` | `0` | `1000` / `1000.5` (off) | `1.5` | Queda livre não linear coincidente com modelo DOP853 ($e = 0{,}008\%$) |
| **Capotamento (sem capotar)** | `-1` | `0` | `3.55` | `1000` / `1000.5` (off) | `40` | Acomoda em $\delta_{ss} = 0{,}809\;\text{rad}$ sem dar volta completa |
| **Capotamento (com giro)** | `-1` | `0` | `3.70` | `1000` / `1000.5` (off) | `40` | Ultrapassa o limiar $u_{\text{crit}} = 3{,}634\;\text{N}\cdot\text{m}$ e gira continuamente |

> **Nota sobre o painel `scada.cus`:** Na configuração padrão salva em `scada.cus`, o `Capture/Scope` está com `time_interval = 6.0` s e `trigger` por borda de subida em `Probe_Omega`. Para ensaios mais longos (como `30` s, `40` s ou `120` s) ou ensaios de condição inicial sem degrau de torque, ajuste `time_interval` no `Capture/Scope` para o valor $T$ da tabela e habilite `Force trigger` se necessário.

### 5.3 Ensaios de Sensibilidade Paramétrica (R4)
Para reproduzir os ensaios de sensibilidade a $l$ e $b$, mantenha `Pulso` desligado (`1000` / `1000.5`) e altere os componentes conforme as tabelas abaixo:

* **Variação do comprimento $l$** ($L = 0{,}5\,l^2$, $C = 1/(4{,}905\,l)$, `Ganho_Inv_K` $= 1/(4{,}905\,l)$, `Ganho_K` $= 4{,}905\,l$):
  * No **topo** (`Ganho_Sinal_s = +1`, `Torque_Manual = 0`, `initial_voltage` $= 4{,}905\,l \cdot 10^{-3}\;\text{V}$, $T = 6\;\text{s}$): mede-se o crescimento exponencial $|\theta(t)|$ para obter $p_+$.
  * Na **base** (`Ganho_Sinal_s = -1`, `initial_voltage = 0`, `Torque_Manual = 0.05` N·m, $T = 40\;\text{s}$): mede-se $\omega_n$ e $\zeta$ na resposta ao degrau.

| Caso $l/l_0$ | $L$ [H] | $C$ [F] | `Ganho_Inv_K` | `Ganho_K` | $p_+$ esperado [$\text{s}^{-1}$] | $\omega_n$ [rad/s] / $\zeta$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `0.5x` ($0{,}5\;\text{m}$) | `0.1250` | `0.407747` | `0.407747` | `2.4525` | `4.233` | `4.429` / `0.0446` |
| `1x` ($1{,}0\;\text{m}$) | `0.5000` | `0.203874` | `0.203874` | `4.9050` | `3.082` | `3.132` / `0.0160` |
| `2x` ($2{,}0\;\text{m}$) | `2.0000` | `0.101937` | `0.101937` | `9.8100` | `2.202` | `2.215` / `0.0056` |
| `4x` ($4{,}0\;\text{m}$) | `8.0000` | `0.050968` | `0.050968` | `19.6200` | `1.563` | `1.566` / `0.0020` |

* **Variação do atrito viscoso $b$** (altera apenas `Amortecimento_R_b`, mantendo $L = 0{,}5\;\text{H}$, $C = 0{,}2038736\;\text{F}$ e ganhos nominais):

| Caso $b/b_0$ | $R$ [$\Omega$] | $p_+$ esperado [$\text{s}^{-1}$] | $\zeta$ esperado | $t_s(2\%)$ na base [s] |
| :---: | :---: | :---: | :---: | :---: |
| `0.1x` | `0.005` | `3.127` | `0.0016` | `800` |
| `1x` | `0.050` | `3.082` | `0.0160` | `80` |
| `10x` | `0.500` | `2.671` | `0.1615` | `7.9` |
| `100x` | `5.000` | `0.900` | `1.596` (superamortecido) | `3.67` |