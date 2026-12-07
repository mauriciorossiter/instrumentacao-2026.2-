# Instruções de Simulação e Demonstração — Fase 2, Entrega Final (E05)

**Título:** Instrumentação Não Ideal e Seus Efeitos no Controle — Sistema: Pêndulo Invertido  
**Arquivos de referência:** `modelo.tse` (esquema completo com estimador de *bias* integrado), painel SCADA `.cus` correspondente e `relatorio.pdf` (Relatório Final)  
**Versão do ambiente:** TyphoonSim / Typhoon HIL Control Center `2026.4` (dispositivo virtual `HIL404`, método `exact`, solver `DAE`/`BDF`, passo máximo $100\,\mu\text{s}$, `rel_tol = 1e-6`, `abs_tol = 1e-9`)

---

## 1. Visão Geral da Entrega Final e Mapa de Cobertura

A **Entrega Final** unifica o equivalente elétrico RLC (E02), a cadeia da IMU MEMS MPU-6050 (E03) e o controle I-PD no topo com análise de pontos de ruptura e estimador de *bias* (E04) em um único ambiente de demonstração no TyphoonSim.

| Item | Conteúdo no Relatório Final | Evidência Principal / Ação no TyphoonSim |
| :--- | :--- | :--- |
| **1** | Sistema físico e equivalente elétrico RLC | Malha série $u \rightarrow R \rightarrow i \rightarrow C \rightarrow L \rightarrow v_g$ ($1\;\text{V} : 1\;\text{N}\cdot\text{m}$; $1\;\text{A} : 1\;\text{rad/s}$; $v_C = K\theta = 4{,}905\;\text{V/rad}$) |
| **2** | Sensor IMU MEMS e localização na malha | Pontas de prova `Medidor_Vc`, `Velocidade_Angular_i` e `Medidor_VL` alimentando os caminhos Ideal e Real |
| **3** | Seis características do instrumento (`C1` a `C6`) | Offset $o_a$ (`C1`), Bias $b_g$ (`C2`), Escala $\varepsilon$ (`C3`), Atraso $\tau_d$ (`C4`), Ruído (`C5`) e Aceleração própria $r\alpha$ (`C6`) + Filtro Complementar ($\tau_c = 0{,}5\;\text{s}$) |
| **4** | Efeito em malha aberta (base, $s = -1$) | Ensaio de condição inicial $\delta_0 = 0{,}30\;\text{rad}$ ($v_C(0) = 1{,}4715\;\text{V}$) isolando cada característica |
| **5** | Controle com instrumento ideal | Controlador I-PD ($K_p = 57{,}405$, $K_d = 8{,}95$, $K_i = 125$) no topo ($s = +1$), $t_s = 0{,}89\;\text{s}$, $MF = 69{,}6^\circ$ |
| **6** | Controle com instrumento real | Comparação entre `Probe_Theta_Real` (vai a $0{,}1000\;\text{rad}$) e `Probe_Theta_Ideal` (planta fica em $0{,}0906\;\text{rad}$, erro oculto de $0{,}0094\;\text{rad} \equiv 46\;\text{mV}$) |
| **7** | Pontos de ruptura (varredura de intensidade) | Limiares previstos vs. observados: $o_a \approx 6\;\text{mg}$, $b_g \approx 0{,}6^\circ/\text{s}$, $\tau_d \approx 56\text{--}58\;\text{ms}$, ruído entre $2\times$ e $5\times$ |
| **8** | Compensação: Estimador de *bias* (`kb_Estimador`) | Realimentação da inovação $e_{\text{inov}} = \theta_{\text{acel}} - \hat{\theta}_m$ via integrador com ganho $k_b = 1\;\text{s}^{-2}$ |
| **9** | Especificação de engenharia e demonstração | Requisitos consolidados de sensor, condicionamento, processamento e roteiro ao vivo de 20 minutos |

---

## 2. Novidades no Esquema `modelo-2.tse` e no Painel SCADA Atualizado

Diferente da versão anterior, o esquema `modelo-2.tse` atualizado já traz **os ganhos exatos da sintonia I-PD do relatório** e **o estimador de *bias* integrado nativamente** ao filtro complementar:

### 2.1 Blocos do Estimador de *Bias* (`C2` Compensado)

Conectado à saída de inovação `CF_Erro` ($\theta_{\text{acel}} - \hat{\theta}_m$):
* `kb_Estimador` (`core/SCADA Input`, `min = 0`, `max = 10`, `unit = "1/s2"`): define o ganho $k_b$ (`0` desliga o estimador; `1` liga com amortecimento crítico $(s+1)^2 = 0$).
* `Bias_Mult` (`core/Product`): multiplica $k_b \cdot (\theta_{\text{acel}} - \hat{\theta}_m)$.
* `Bias_Integ` (`core/Integrator`): integra a inovação ponderada, gerando a estimativa $\hat{b}_g$ monitorada em **`Probe_Bias_Est`**.
* `CF_Soma` (`signs = "+++"`): soma o termo proporcional do filtro complementar (`CF_Banda`), a velocidade do giroscópio (`Probe_Omega_Real`) e a correção do estimador (`Bias_Integ`) antes da integração final em `CF_Integ` (`Probe_Theta_Real`).

### 2.2 Verificação dos Parâmetros Salvos no `modelo-2.tse` vs. Relatório Final

Antes de iniciar a demonstração, verifique os seguintes blocos no `modelo-2.tse`:

| Bloco no `.tse` | Parâmetro | Valor Salvo no `.tse` | Ajuste Necessário para Ensaios no Topo |
| :--- | :--- | :--- | :--- |
| **`Ganho_Sinal_s`** | `gain` | `1` *(padrão)* | **`+1`** para topo ($\theta=0$); **`-1`** para base ($\delta=\theta-\pi$) |
| **`Chave_W_Ideal` / `Chave_Th_Ideal`** | `gain` | `0` | **`0`** para medição real; **`1`** para medição ideal |
| **`Chave_W_Real` / `Chave_Th_Real`** | `gain` | `1` *(padrão)* | **`1`** para medição real; **`0`** para medição ideal |
| **`Ganho_neg_Kp` / `Ganho_neg_Kd` / `Ganho_Ki`** | `gain` | `-57.405` / `-8.95` / `125` | Já configurados com a sintonia exata do relatório ($\beta = 0$) |
| **`Gyro_Ganho` / `Gyro_Vies`** | `gain` / `def_value` | `1.03` / `0.0087266` | Já configurados com $+3\%$ e $0{,}5^\circ/\text{s}$ |
| **`Acc_Ganho` / `Acc_Offset`** | `gain` / `def_value` | `1.0` / `0.04905` | Ajustar `Acc_Ganho = 1.03` e `Acc_Offset = -0.04905` ($-5\;\text{mg}$, pior caso no topo) |
| **`simulation_time`** | *Model Settings* | `30` s | Usar `14` s nos ensaios de controle no topo e `30` s em malha aberta |

### 2.3 Controles e Sinais no Painel SCADA Atualizado

* **Entradas SCADA (`TextBoxMacro` e `CheckBoxMacro`):**
  * `Referencia` (`Text box`, padrão `0.1` rad)
  * `Perturbacao` (`N.m`, padrão `0.0`)
  * `Torque_Manual` (`N.m`, padrão `0.0`)
  * `Acc_Offset` (`m/s²`, valor salvo `-0.04095` — corrigir para **`-0.04905`** antes de aplicar)
  * `Gyro_Vies` (`rad/s`, valor salvo `0.087266` [$5^\circ/\text{s}$] — usar **`0.008727`** para $0{,}5^\circ/\text{s}$ nominal)
  * `kb_Estimador` (`1/s2`, valor salvo `1` — usar **`0`** para sem estimador e **`1`** para com estimador)
  * `Chave_Controle` (`Malha Fechada`, `True` = `1.0`, `False` = `0.0`)
* **Sinais no `Capture/Scope` (9 canais configurados a `2000.0` Hz):**
  * **Viewport 1 (Ângulos):** `Probe_Theta_Real` (medido), `Probe_Theta_Ideal` (planta real), além de `Probe_Referencia` e `Probe_Theta_Acel`.
  * **Viewport 2 (Velocidades):** `Probe_Omega_Ideal` e `Probe_Omega_Real`.
  * **Viewport 3 (Torque):** `Probe_Torque_Controle` ($u$) e `Probe_Perturbacao` ($d$).
  * **Canal 8:** `Probe_Bias_Est` ($\hat{b}_g$, convergência do estimador de *bias*).

> **Atenção no `Capture/Scope`:** O `time_interval` padrão salvo no `.cus` é `6.0` s. Altere para **`14.0` s** nos ensaios em malha fechada (ou **`30.0` s** em malha aberta) para capturar a partida do filtro ($0\text{--}6\;\text{s}$) e o degrau em $t = 6\;\text{s}$ completo.

---

## 3. Roteiro de Execução dos Ensaios do Relatório Final

### 3.1 Etapa A — Controle com Instrumento Ideal (Item 5)
1. Configure no `.tse`: `Ganho_Sinal_s = 1`, `Chave_W_Ideal = 1`, `Chave_Th_Ideal = 1`, `Chave_W_Real = 0`, `Chave_Th_Real = 0`, `Ref_Degrau` (`step_time = 6`, `final_value = 0.1`), `Pert_Degrau` (`final_value = 0`).
2. Compile e garanta no SCADA: `Malha Fechada = True`, `Referencia = 0.0`, `Perturbacao = 0.0`.
3. **Resultados esperados:** `Probe_Theta_Ideal` acomoda em $0{,}1000\;\text{rad}$ com $e_{ss} = 0{,}0000\;\text{rad}$, $t_s(2\%) = 0{,}89\;\text{s}$, $M_p = 1{,}2\%$, $\vert u \vert_{\text{máx}} = 0{,}591\;\text{N}\cdot\text{m}$ e $u_{\text{RMS}} = 0{,}0000\;\text{N}\cdot\text{m}$.

### 3.2 Etapa B — Controle com Instrumento Real Nominal (Item 6)
1. Comute para realimentação real no `.tse`: `Chave_W_Ideal = 0`, `Chave_Th_Ideal = 0`, `Chave_W_Real = 1`, `Chave_Th_Real = 1`, `Acc_Ganho = 1.03`.
2. No SCADA, ajuste `kb_Estimador = 0`, `Acc_Offset = -0.04905` ($-5\;\text{mg}$) e `Gyro_Vies = 0.008727` ($0{,}5^\circ/\text{s}$).
3. **Resultados esperados (Degrau $r = 0{,}10\;\text{rad}$ em $t = 6\;\text{s}$):**
   * `Probe_Theta_Real` (o que o controlador vê): acomoda em **$0{,}1000\;\text{rad}$** ($e_{ss,\text{med}} = 0{,}0000\;\text{rad}$).
   * `Probe_Theta_Ideal` (ângulo físico da planta): acomoda em **$0{,}0906\;\text{rad}$**, deixando um erro oculto de **$0{,}0094\;\text{rad}$** ($46\;\text{mV}$ em $v_C$, $94\%$ da tolerância de $0{,}01\;\text{rad}$), com $t_s = 1{,}01\;\text{s}$, $M_p = 0{,}6\%$, $\vert u \vert_{\text{máx}} = 0{,}602\;\text{N}\cdot\text{m}$ e $u_{\text{RMS}} = 0{,}0073\;\text{N}\cdot\text{m}$.
4. **Perturbação em degrau ($d = 0{,}5\;\text{N}\cdot\text{m}$):** Zere `Ref_Degrau`, ajuste `Pert_Degrau` (`step_time = 6`, `final_value = 0.5`). Desvio real máximo de $0{,}0078\;\text{rad}$ e retorno à faixa $\pm 0{,}005\;\text{rad}$ em $0{,}53\;\text{s}$.

### 3.3 Etapa C — Demonstração dos Pontos de Ruptura (Item 7)
Com `Ref_Degrau` em $0{,}10\;\text{rad}$ ($t = 6\;\text{s}$) e `kb_Estimador = 0`, teste cada limiar no SCADA / `.tse`:
* **Bias do giroscópio (`Gyro_Vies`):** Altere de `0.008727` ($0{,}5^\circ/\text{s}$) para **`0.01745`** ($1{,}0^\circ/\text{s}$, acima do limiar de $0{,}57\text{--}0{,}6^\circ/\text{s}$) $\rightarrow$ $e_{ss}$ real sobe para $0{,}0137\;\text{rad}$ (viola $\le 0{,}01\;\text{rad}$).
* **Offset do acelerômetro (`Acc_Offset`):** Volte `Gyro_Vies = 0.008727` e altere `Acc_Offset` de `-0.04905` ($-5\;\text{mg}$) para **`-0.0981`** ($-10\;\text{mg}$, acima do limiar de $5{,}6\text{--}6{,}0\;\text{mg}$) $\rightarrow$ $e_{ss}$ real sobe para $0{,}0144\;\text{rad}$ (viola $\le 0{,}01\;\text{rad}$).
* **Atraso adicional ($\tau_d$):** Insira um bloco `core/Transport Delay` de **`0.060` s** ($60\;\text{ms}$) na saída de `Probe_Theta_Real` e `Probe_Omega_Real` $\rightarrow$ ultrapassa os limiares de $56\;\text{ms}$ ($u_{\text{RMS}}$) e $58\;\text{ms}$ ($t_s$), levando a malha à oscilação quase sustentada ($\tau_d \approx 61\;\text{ms}$).

### 3.4 Etapa D — Ação de Projeto: Estimador de *Bias* (Item 8)
1. Simule uma deriva térmica severa ajustando no SCADA: `Gyro_Vies = 0.087266` ($5{,}0^\circ/\text{s}$) e `Acc_Offset = -0.04905`.
2. **Sem estimador (`kb_Estimador = 0`):** A planta acomoda em $0{,}0513\;\text{rad}$ ($e_{ss} = 0{,}0487\;\text{rad}$, quase $5\times$ acima do limite), embora `Probe_Theta_Real` mostre $0{,}1000\;\text{rad}$.
3. **Com estimador (`kb_Estimador = 1`):** Observe `Probe_Bias_Est` convergir para $\approx 0{,}0873\;\text{rad/s}$ durante os $6\;\text{s}$ iniciais; após o degrau em $t = 6\;\text{s}$, `Probe_Theta_Ideal` acomoda em **$0{,}0949\;\text{rad}$**, reduzindo $e_{ss}$ de $0{,}0487\;\text{rad}$ para **$0{,}0051\;\text{rad}$** (valor residual devido apenas ao offset de $5\;\text{mg}$ do acelerômetro), com $t_s = 1{,}02\;\text{s}$ e $u_{\text{RMS}} = 0{,}0077\;\text{N}\cdot\text{m}$.

---

## 4. Roteiro Cronometrado da Apresentação ao Vivo (20 Minutos)

Tenha o `modelo-2.tse` compilado e o painel SCADA aberto antes do início da apresentação:

| Intervalo | Ação no TyphoonSim / SCADA | Mensagem-Chave para a Banca |
| :--- | :--- | :--- |
| **0 – 2 min** | Exibir `modelo-2.tse` (diagrama de blocos) | Mostrar os 4 subsistemas, a analogia $4{,}905\;\text{V/rad}$ e $1\;\text{A}:1\;\text{rad/s}$, e a comutação Ideal vs. Real. |
| **2 – 5 min** | Rodar malha fechada **Ideal** ($r = 0{,}10\;\text{rad}$ e $d = 0{,}5\;\text{N}\cdot\text{m}$) | Comprovar que o controlador I-PD atende a todos os critérios ($t_s = 0{,}89\;\text{s}$, $e_{ss} = 0$, $MF = 69{,}6^\circ$). |
| **5 – 9 min** | Comutar para malha aberta na base ($s = -1$, $\delta_0 = 0{,}30\;\text{rad}$) | Mostrar a assinatura isolada de `C1` a `C6`: erro de escala domina $\omega$, $r\alpha$ domina $\theta$ transitório, e apenas $o_a$ e $b_g$ geram erro estático. |
| **9 – 13 min** | Voltar ao topo ($s = +1$), malha fechada **Real** (`kb_Estimador = 0`) | Destacar a **"ilusão do integrador"**: `Probe_Theta_Real` vai a $0{,}1000\;\text{rad}$, mas a planta real (`Probe_Theta_Ideal`) fica em $0{,}0906\;\text{rad}$ ($46\;\text{mV}$ em $v_C$, $94\%$ do limite). |
| **13 – 16 min** | Alterar no SCADA `Gyro_Vies = 0.01745` ($1^\circ/\text{s}$), depois `Acc_Offset = -0.0981` ($10\;\text{mg}$), e atraso de $60\;\text{ms}$ | Confirmar experimentalmente os pontos de ruptura previstos analiticamente antes da simulação. |
| **16 – 19 min** | Fixar `Gyro_Vies = 0.087266` ($5^\circ/\text{s}$) e alternar `kb_Estimador` de `0` para `1` | Mostrar `Probe_Bias_Est` rastreando a deriva e reduzindo o erro físico da planta de $0{,}0487\;\text{rad}$ para $0{,}0051\;\text{rad}$, discutindo o custo de partida ($6\;\text{s}$) e $+6\%$ em $u_{\text{RMS}}$. |
| **19 – 20 min** | Encerrar com a síntese de especificação (Tabela 12) | Concluir a ordem de prioridade de engenharia: estabilidade de *bias*/offset $\rightarrow$ atraso $\le 15\;\text{ms}$ $\rightarrow$ montagem próxima ao pivô. |