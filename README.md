<!DOCTYPE html>
<html>
<head>
<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: var(--font-sans, sans-serif); color: var(--color-text-primary); background: transparent; }

.tabs { display: flex; gap: 4px; margin-bottom: 1.5rem; flex-wrap: wrap; }
.tab { padding: 7px 14px; font-size: 13px; border: 0.5px solid var(--color-border-secondary); border-radius: var(--border-radius-md); cursor: pointer; background: transparent; color: var(--color-text-secondary); transition: all .15s; }
.tab.active { background: var(--color-background-secondary); color: var(--color-text-primary); border-color: var(--color-border-primary); font-weight: 500; }
.tab:hover:not(.active) { background: var(--color-background-secondary); }

.panel { display: none; }
.panel.active { display: block; }

.section-title { font-size: 15px; font-weight: 500; margin-bottom: 1rem; padding-bottom: 8px; border-bottom: 0.5px solid var(--color-border-tertiary); }

.grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; margin-bottom: 1.5rem; }
.grid3 { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; margin-bottom: 1.5rem; }
.grid4 { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; margin-bottom: 1.5rem; }

.card { background: var(--color-background-primary); border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-lg); padding: 1rem 1.25rem; }
.card-sm { background: var(--color-background-secondary); border-radius: var(--border-radius-md); padding: 12px; }

.metric-card { background: var(--color-background-secondary); border-radius: var(--border-radius-md); padding: 14px; }
.metric-label { font-size: 12px; color: var(--color-text-secondary); margin-bottom: 4px; }
.metric-value { font-size: 22px; font-weight: 500; }
.metric-sub { font-size: 11px; color: var(--color-text-tertiary); margin-top: 2px; }

.badge { display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: 11px; font-weight: 500; }
.badge-blue { background: var(--color-background-info); color: var(--color-text-info); }
.badge-green { background: var(--color-background-success); color: var(--color-text-success); }
.badge-amber { background: var(--color-background-warning); color: var(--color-text-warning); }
.badge-red { background: var(--color-background-danger); color: var(--color-text-danger); }

.code-block { background: var(--color-background-secondary); border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-md); padding: 14px; font-family: var(--font-mono, monospace); font-size: 12px; line-height: 1.7; color: var(--color-text-primary); overflow-x: auto; margin-bottom: 1rem; white-space: pre; }

.formula-box { background: var(--color-background-secondary); border-left: 3px solid var(--color-border-info); border-radius: 0 var(--border-radius-md) var(--border-radius-md) 0; padding: 12px 16px; margin-bottom: 10px; }
.formula-box .formula { font-family: var(--font-mono, monospace); font-size: 13px; font-weight: 500; color: var(--color-text-info); }
.formula-box .desc { font-size: 12px; color: var(--color-text-secondary); margin-top: 4px; }

.flow-step { display: flex; align-items: flex-start; gap: 14px; margin-bottom: 12px; }
.step-num { width: 28px; height: 28px; border-radius: 50%; background: var(--color-background-info); color: var(--color-text-info); font-size: 12px; font-weight: 500; display: flex; align-items: center; justify-content: center; flex-shrink: 0; }
.step-content { flex: 1; }
.step-title { font-size: 13px; font-weight: 500; margin-bottom: 3px; }
.step-desc { font-size: 12px; color: var(--color-text-secondary); line-height: 1.5; }

.arrow-down { text-align: center; color: var(--color-text-tertiary); margin: 4px 0; font-size: 16px; }

.module-row { display: flex; gap: 10px; margin-bottom: 1.5rem; }
.module-box { flex: 1; background: var(--color-background-primary); border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-lg); padding: 14px; }
.module-icon { font-size: 20px; margin-bottom: 8px; }
.module-name { font-size: 13px; font-weight: 500; margin-bottom: 4px; }
.module-file { font-size: 11px; color: var(--color-text-tertiary); font-family: var(--font-mono, monospace); margin-bottom: 8px; }
.module-desc { font-size: 12px; color: var(--color-text-secondary); line-height: 1.5; }

.risk-bar { height: 8px; border-radius: 4px; background: var(--color-background-secondary); overflow: hidden; margin: 6px 0; }
.risk-fill { height: 100%; border-radius: 4px; }

table { width: 100%; border-collapse: collapse; font-size: 13px; }
th { text-align: left; padding: 8px 10px; font-size: 11px; font-weight: 500; color: var(--color-text-secondary); border-bottom: 0.5px solid var(--color-border-tertiary); text-transform: uppercase; letter-spacing: 0.04em; }
td { padding: 8px 10px; border-bottom: 0.5px solid var(--color-border-tertiary); }
tr:last-child td { border-bottom: none; }

.alert { border-radius: var(--border-radius-md); padding: 10px 14px; font-size: 12px; line-height: 1.6; margin-bottom: 10px; }
.alert-red { background: var(--color-background-danger); color: var(--color-text-danger); border: 0.5px solid var(--color-border-danger); }
.alert-amber { background: var(--color-background-warning); color: var(--color-text-warning); border: 0.5px solid var(--color-border-warning); }
.alert-green { background: var(--color-background-success); color: var(--color-text-success); border: 0.5px solid var(--color-border-success); }

.live-sim { background: var(--color-background-primary); border: 0.5px solid var(--color-border-tertiary); border-radius: var(--border-radius-lg); padding: 1rem; }
.price-display { font-size: 28px; font-weight: 500; font-family: var(--font-mono, monospace); }
.price-change { font-size: 13px; margin-left: 8px; }
.sim-grid { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 10px; margin-top: 12px; }
.sim-field { background: var(--color-background-secondary); border-radius: var(--border-radius-md); padding: 10px; text-align: center; }
.sim-field-label { font-size: 11px; color: var(--color-text-tertiary); margin-bottom: 4px; }
.sim-field-value { font-size: 16px; font-weight: 500; font-family: var(--font-mono, monospace); }

.fib-level { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
.fib-pct { font-size: 12px; font-weight: 500; width: 40px; font-family: var(--font-mono, monospace); }
.fib-bar-wrap { flex: 1; height: 6px; background: var(--color-background-secondary); border-radius: 3px; overflow: hidden; }
.fib-bar-fill { height: 100%; border-radius: 3px; }
.fib-price { font-size: 12px; font-family: var(--font-mono, monospace); color: var(--color-text-secondary); width: 70px; text-align: right; }
.fib-role { font-size: 11px; width: 60px; text-align: right; }

button.action-btn { padding: 8px 18px; font-size: 13px; border: 0.5px solid var(--color-border-secondary); border-radius: var(--border-radius-md); background: transparent; color: var(--color-text-primary); cursor: pointer; transition: all .15s; }
button.action-btn:hover { background: var(--color-background-secondary); }
button.action-btn.primary { background: var(--color-background-info); color: var(--color-text-info); border-color: transparent; }
</style>
</head>
<body>
<div style="padding: 1.5rem 0">

<div style="margin-bottom: 1.5rem">
  <span class="badge badge-blue">Sistema Local · Python · Offline</span>
  <span style="margin-left: 8px" class="badge badge-amber">Scalping · 1 min</span>
  <span style="margin-left: 8px" class="badge badge-green">Conta $10.000</span>
</div>

<div class="tabs">
  <button class="tab active" onclick="showPanel('overview')">Visão Geral</button>
  <button class="tab" onclick="showPanel('architecture')">Arquitetura</button>
  <button class="tab" onclick="showPanel('formulas')">Fórmulas</button>
  <button class="tab" onclick="showPanel('logic')">Lógica de Trade</button>
  <button class="tab" onclick="showPanel('simulation')">Simulação $10k</button>
  <button class="tab" onclick="showPanel('risks')">Riscos</button>
</div>

<!-- OVERVIEW -->
<div id="panel-overview" class="panel active">
  <p class="section-title">Visão Geral do Sistema</p>
  
  <div class="grid4">
    <div class="metric-card">
      <div class="metric-label">Capital base</div>
      <div class="metric-value">$10.000</div>
      <div class="metric-sub">conta de operação</div>
    </div>
    <div class="metric-card">
      <div class="metric-label">Risco máx./trade</div>
      <div class="metric-value">1%</div>
      <div class="metric-sub">= $100,00</div>
    </div>
    <div class="metric-card">
      <div class="metric-label">Tempo máximo</div>
      <div class="metric-value">60s</div>
      <div class="metric-sub">por operação</div>
    </div>
    <div class="metric-card">
      <div class="metric-label">Unidade base</div>
      <div class="metric-value">0,01</div>
      <div class="metric-sub">microlote (1.000 uni)</div>
    </div>
  </div>

  <div class="grid2">
    <div class="card">
      <div style="font-size:13px; font-weight:500; margin-bottom:12px">Ciclo de Decisão do Agente</div>
      <div class="flow-step">
        <div class="step-num">1</div>
        <div class="step-content">
          <div class="step-title">Coleta de dados (candles M1)</div>
          <div class="step-desc">OHLCV dos últimos 50 candles. Spread, bid/ask em tempo real via API REST/WebSocket da corretora.</div>
        </div>
      </div>
      <div class="arrow-down">↓</div>
      <div class="flow-step">
        <div class="step-num">2</div>
        <div class="step-content">
          <div class="step-title">Análise técnica + Fibonacci</div>
          <div class="step-desc">Detecta swing high/low, calcula níveis de retração e extensão. Valida momentum (preço atual − preço anterior).</div>
        </div>
      </div>
      <div class="arrow-down">↓</div>
      <div class="flow-step">
        <div class="step-num">3</div>
        <div class="step-content">
          <div class="step-title">Cálculo automático de parâmetros</div>
          <div class="step-desc">Lote ideal, stop loss, take profit, margem requerida — tudo via fórmulas determinísticas.</div>
        </div>
      </div>
      <div class="arrow-down">↓</div>
      <div class="flow-step">
        <div class="step-num">4</div>
        <div class="step-content">
          <div class="step-title">Execução + monitoramento</div>
          <div class="step-desc">Envia ordem via API. Monitora em loop de 100ms. Fecha em TP, SL ou timeout de 60s.</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div style="font-size:13px; font-weight:500; margin-bottom:12px">Pares de moedas recomendados</div>
      <table>
        <thead><tr><th>Par</th><th>Spread típico</th><th>Pip value</th><th>Prioridade</th></tr></thead>
        <tbody>
          <tr><td>EUR/USD</td><td>0,1–0,5 pip</td><td>$0,10/micro</td><td><span class="badge badge-green">Alta</span></td></tr>
          <tr><td>GBP/USD</td><td>0,3–0,8 pip</td><td>$0,10/micro</td><td><span class="badge badge-green">Alta</span></td></tr>
          <tr><td>USD/JPY</td><td>0,2–0,5 pip</td><td>~$0,09/micro</td><td><span class="badge badge-blue">Média</span></td></tr>
          <tr><td>USD/CHF</td><td>0,3–0,7 pip</td><td>~$0,11/micro</td><td><span class="badge badge-blue">Média</span></td></tr>
          <tr><td>AUD/USD</td><td>0,4–0,9 pip</td><td>$0,10/micro</td><td><span class="badge badge-amber">Baixa</span></td></tr>
        </tbody>
      </table>
      <div style="margin-top:14px; font-size:12px; color:var(--color-text-secondary)">
        Operar apenas em sessões de liquidez alta: Londres (8h–16h GMT) e Nova York (13h–21h GMT). Evitar sobreposição fina e horas de rollover (22h GMT).
      </div>
    </div>
  </div>
</div>

<!-- ARCHITECTURE -->
<div id="panel-architecture" class="panel">
  <p class="section-title">Arquitetura Técnica Modular</p>

  <div class="module-row">
    <div class="module-box">
      <div class="module-icon">📡</div>
      <div class="module-name">data_collector.py</div>
      <div class="module-file">módulo: coleta</div>
      <div class="module-desc">Conecta via WebSocket à API da corretora. Coleta candles M1, preço bid/ask, volume. Normaliza para DataFrame pandas.</div>
    </div>
    <div class="module-box">
      <div class="module-icon">🧠</div>
      <div class="module-name">decision_engine.py</div>
      <div class="module-file">módulo: análise</div>
      <div class="module-desc">Aplica indicadores via TA-Lib. Calcula Fibonacci, detecta tendência, valida sinal de entrada com momentum e RSI.</div>
    </div>
    <div class="module-box">
      <div class="module-icon">🛡️</div>
      <div class="module-name">risk_manager.py</div>
      <div class="module-file">módulo: risco</div>
      <div class="module-desc">Calcula lote ideal, SL, TP, margem. Verifica limites diários. Bloqueia operação se drawdown exceder 3%.</div>
    </div>
    <div class="module-box">
      <div class="module-icon">⚡</div>
      <div class="module-name">order_executor.py</div>
      <div class="module-file">módulo: execução</div>
      <div class="module-desc">Envia ordens via REST API. Monitora em loop assíncrono. Fecha posição por TP, SL ou timeout de 60s.</div>
    </div>
  </div>

  <div class="grid2">
    <div class="card">
      <div style="font-size:13px;font-weight:500;margin-bottom:10px">Estrutura de arquivos</div>
      <div class="code-block">forex_agent/
├── main.py               # ponto de entrada
├── config.yaml           # parâmetros configuráveis
├── modules/
│   ├── data_collector.py
│   ├── decision_engine.py
│   ├── risk_manager.py
│   └── order_executor.py
├── utils/
│   ├── fibonacci.py
│   └── indicators.py
├── logs/
│   └── trades.csv        # histórico
└── docker/
    ├── Dockerfile
    └── docker-compose.yml</div>
    </div>
    <div class="card">
      <div style="font-size:13px;font-weight:500;margin-bottom:10px">Stack técnica</div>
      <table>
        <thead><tr><th>Lib / Tool</th><th>Uso</th></tr></thead>
        <tbody>
          <tr><td><code>pandas</code></td><td>DataFrames de candles</td></tr>
          <tr><td><code>numpy</code></td><td>cálculos numéricos</td></tr>
          <tr><td><code>TA-Lib</code></td><td>indicadores técnicos</td></tr>
          <tr><td><code>asyncio</code></td><td>monitoramento assíncrono</td></tr>
          <tr><td><code>websockets</code></td><td>feed de preço em tempo real</td></tr>
          <tr><td><code>requests</code></td><td>REST API da corretora</td></tr>
          <tr><td><code>PyYAML</code></td><td>configuração externa</td></tr>
          <tr><td><code>Docker</code></td><td>containerização local/VPS</td></tr>
        </tbody>
      </table>
    </div>
  </div>

  <div class="card">
    <div style="font-size:13px;font-weight:500;margin-bottom:10px">Configuração — config.yaml</div>
    <div class="code-block">account:
  balance: 10000.0
  currency: "USD"
  leverage: 100
  max_risk_pct: 0.01        # 1% por trade
  max_daily_drawdown: 0.03  # 3% máximo no dia

trading:
  symbol: "EURUSD"
  timeframe: "M1"
  max_trade_duration_sec: 60
  lot_unit: 0.01            # microlote

broker:
  api_url: "https://api.corretora.com"
  ws_url:  "wss://stream.corretora.com"
  api_key: "${BROKER_API_KEY}"   # via env var

strategy:
  fib_lookback_candles: 20
  momentum_threshold: 0.0002
  min_rr_ratio: 1.5         # risco/retorno mínimo</div>
  </div>
</div>

<!-- FORMULAS -->
<div id="panel-formulas" class="panel">
  <p class="section-title">Implementação Completa das Fórmulas</p>

  <div class="grid2">
    <div>
      <div style="font-size:13px;font-weight:500;margin-bottom:10px">Gestão de posição e risco</div>

      <div class="formula-box">
        <div class="formula">Lote = (Capital × Risco%) / (SL_pips × PipValue)</div>
        <div class="desc">Capital=$10.000, Risco=1%, SL=10 pips, PipValue=$0,10/micro → Lote = (10000×0,01)/(10×0,10) = 10 microlotes</div>
      </div>

      <div class="formula-box">
        <div class="formula">PipValue_micro = 0.10 USD (pares XXX/USD)</div>
        <div class="desc">Para USD/JPY: PipValue = (0.01/CotacaoJPY)×1000. Para EUR/USD padrão: $10 por pip por lote standard.</div>
      </div>

      <div class="formula-box">
        <div class="formula">Margem = (Lote × ContractSize) / Alavancagem</div>
        <div class="desc">Lote=0,10, ContractSize=100.000, Alavancagem=100 → Margem = (0,10×100.000)/100 = $100,00</div>
      </div>

      <div class="formula-box">
        <div class="formula">Risco_$  = Lote × SL_pips × PipValue</div>
        <div class="desc">Confirma que o risco em dólar nunca ultrapassa 1% do capital. Verificação dupla antes da execução.</div>
      </div>
    </div>

    <div>
      <div style="font-size:13px;font-weight:500;margin-bottom:10px">Fibonacci — cálculo completo</div>

      <div class="formula-box">
        <div class="formula">DP = Topo − Fundo</div>
        <div class="desc">Distância total do swing detectado. Ex: Topo=1.0950, Fundo=1.0890 → DP=0.0060 (60 pips)</div>
      </div>

      <div class="formula-box">
        <div class="formula">Nível_retração = Topo − (DP × pct)</div>
        <div class="desc">23.6%→1.09359 | 38.2%→1.09271 | 50%→1.09200 | 61.8%→1.09129 | 76.4%→1.09042</div>
      </div>

      <div class="formula-box">
        <div class="formula">Extensão_100% = Topo + DP</div>
        <div class="desc">Target conservador para take profit. Extensão 161.8%: Topo + (DP × 1.618) = target agressivo.</div>
      </div>

      <div class="formula-box">
        <div class="formula">φ = 1.618 | 1/φ = 0.618 | φ² = 2.618</div>
        <div class="desc">Razão áurea e suas derivadas usadas nas extensões de Fibonacci para projeção de alvos.</div>
      </div>
    </div>
  </div>

  <div class="card">
    <div style="font-size:13px;font-weight:500;margin-bottom:10px">Métricas de desempenho — cálculo contínuo</div>
    <div class="grid3">
      <div class="formula-box" style="margin-bottom:0">
        <div class="formula">E = (WR × AvgWin) − (LR × AvgLoss)</div>
        <div class="desc">Expectância matemática. Deve ser positivo. Ex: (0.55×$80)−(0.45×$60) = $44−$27 = +$17/trade</div>
      </div>
      <div class="formula-box" style="margin-bottom:0">
        <div class="formula">PF = Lucro_Total / Prejuízo_Total</div>
        <div class="desc">Profit Factor aceitável ≥ 1.3. Abaixo de 1.0 = sistema deficitário. Calcular a cada 20 trades.</div>
      </div>
      <div class="formula-box" style="margin-bottom:0">
        <div class="formula">Payoff = AvgWin / AvgLoss</div>
        <div class="desc">Relação ganho médio/perda média. Com Payoff=1.5 basta 40% de win rate para ser lucrativo.</div>
      </div>
    </div>
  </div>

  <div class="card" style="margin-top:12px">
    <div style="font-size:13px;font-weight:500;margin-bottom:10px">Código Python — risk_manager.py</div>
    <div class="code-block">import numpy as np

class RiskManager:
    def __init__(self, capital=10000, risk_pct=0.01, leverage=100):
        self.capital      = capital
        self.risk_pct     = risk_pct
        self.leverage     = leverage
        self.pip_value    = 0.10        # microlote, pares XXX/USD
        self.contract_size= 1000        # microlote = 1.000 unidades

    def calculate_lot(self, sl_pips: float) -> float:
        """Lote = (Capital × Risco%) / (SL_pips × PipValue)"""
        risk_amount = self.capital * self.risk_pct          # $100
        lot = risk_amount / (sl_pips * self.pip_value)      # lote em microlotes
        return round(lot, 2)

    def calculate_margin(self, lot: float) -> float:
        """Margem = (Lot × ContractSize) / Alavancagem"""
        return (lot * self.contract_size) / self.leverage

    def verify_risk(self, lot: float, sl_pips: float) -> bool:
        """Confirma que risco efetivo ≤ 1% do capital"""
        actual_risk = lot * sl_pips * self.pip_value
        return actual_risk <= (self.capital * self.risk_pct)

    def expected_value(self, win_rate, avg_win, avg_loss) -> float:
        """E = (WR × AvgWin) − (LR × AvgLoss)"""
        loss_rate = 1 - win_rate
        return (win_rate * avg_win) - (loss_rate * avg_loss)

    def profit_factor(self, gross_profit, gross_loss) -> float:
        """PF = Lucro_Total / Prejuízo_Total"""
        if gross_loss == 0: return float('inf')
        return gross_profit / abs(gross_loss)</div>
  </div>
</div>

<!-- LOGIC -->
<div id="panel-logic" class="panel">
  <p class="section-title">Lógica de Trading — Fluxo Completo</p>

  <div class="grid2">
    <div class="card">
      <div style="font-size:13px;font-weight:500;margin-bottom:12px">Algoritmo de detecção de sinal</div>
      <div class="code-block">class DecisionEngine:
    def __init__(self, lookback=20):
        self.lookback = lookback

    def find_swing_points(self, highs, lows):
        """Detecta swing high e low nos últimos N candles"""
        swing_high = np.max(highs[-self.lookback:])
        swing_low  = np.min(lows[-self.lookback:])
        return swing_high, swing_low

    def fibonacci_levels(self, top, bottom, direction='up'):
        """Calcula todos os níveis de retração e extensão"""
        dp = top - bottom   # distância do swing
        pcts = [0.0, 0.236, 0.382, 0.5, 0.618, 0.764, 1.0]
        
        if direction == 'up':
            levels = {f"{p*100:.1f}%": top - (dp * p)
                      for p in pcts}
            levels['100.0%_ext'] = top + dp
            levels['161.8%_ext'] = top + (dp * 1.618)
        else:
            levels = {f"{p*100:.1f}%": bottom + (dp * p)
                      for p in pcts}
        return levels

    def momentum(self, close_prices):
        """Momentum = Preço atual - Preço N períodos atrás"""
        return close_prices[-1] - close_prices[-3]

    def generate_signal(self, df) -> dict | None:
        high = df['high'].values
        low  = df['low'].values
        close= df['close'].values
        
        swing_h, swing_l = self.find_swing_points(high, low)
        fib = self.fibonacci_levels(swing_h, swing_l)
        mom = self.momentum(close)
        spread= df['ask'].iloc[-1] - df['bid'].iloc[-1]
        
        current = close[-1]
        entry_zone_low  = fib['38.2%']
        entry_zone_high = fib['61.8%']
        
        # Sinal BUY: preço na zona de retração + momentum positivo
        if (entry_zone_low <= current <= entry_zone_high
                and mom > 0.0002
                and spread < 0.0005):
            return {
                'direction': 'BUY',
                'entry': df['ask'].iloc[-1],
                'sl':    fib['76.4%'],           # SL abaixo de 76.4%
                'tp':    fib['100.0%_ext'],      # TP na extensão 100%
                'fib_entry_level': '50%'
            }
        return None</div>
    </div>

    <div>
      <div class="card" style="margin-bottom:12px">
        <div style="font-size:13px;font-weight:500;margin-bottom:10px">Fibonacci — visualização</div>
        <div style="font-size:11px;color:var(--color-text-tertiary);margin-bottom:10px">Swing: Topo=1.0950 | Fundo=1.0890 | DP=60 pips</div>

        <div class="fib-level">
          <div class="fib-pct">0%</div>
          <div class="fib-bar-wrap"><div class="fib-bar-fill" style="width:100%;background:var(--color-background-danger)"></div></div>
          <div class="fib-price">1.09500</div>
          <div class="fib-role"><span class="badge badge-red" style="font-size:10px">Topo</span></div>
        </div>
        <div class="fib-level">
          <div class="fib-pct">23.6%</div>
          <div class="fib-bar-wrap"><div class="fib-bar-fill" style="width:80%;background:#3B8BD4"></div></div>
          <div class="fib-price">1.09359</div>
          <div class="fib-role"><span class="badge badge-blue" style="font-size:10px">Fraco</span></div>
        </div>
        <div class="fib-level">
          <div class="fib-pct">38.2%</div>
          <div class="fib-bar-wrap"><div class="fib-bar-fill" style="width:65%;background:#1D9E75"></div></div>
          <div class="fib-price">1.09271</div>
          <div class="fib-role"><span class="badge badge-green" style="font-size:10px">Entrada</span></div>
        </div>
        <div class="fib-level">
          <div class="fib-pct" style="color:var(--color-text-warning);font-weight:700">50%</div>
          <div class="fib-bar-wrap"><div class="fib-bar-fill" style="width:50%;background:#EF9F27"></div></div>
          <div class="fib-price" style="color:var(--color-text-warning)">1.09200</div>
          <div class="fib-role"><span class="badge badge-amber" style="font-size:10px">Ideal</span></div>
        </div>
        <div class="fib-level">
          <div class="fib-pct" style="color:var(--color-text-warning);font-weight:700">61.8%</div>
          <div class="fib-bar-wrap"><div class="fib-bar-fill" style="width:38%;background:#EF9F27"></div></div>
          <div class="fib-price" style="color:var(--color-text-warning)">1.09129</div>
          <div class="fib-role"><span class="badge badge-green" style="font-size:10px">Entrada</span></div>
        </div>
        <div class="fib-level">
          <div class="fib-pct">76.4%</div>
          <div class="fib-bar-wrap"><div class="fib-bar-fill" style="width:24%;background:#E24B4A"></div></div>
          <div class="fib-price">1.09042</div>
          <div class="fib-role"><span class="badge badge-red" style="font-size:10px">Stop</span></div>
        </div>
        <div class="fib-level">
          <div class="fib-pct">100%</div>
          <div class="fib-bar-wrap"><div class="fib-bar-fill" style="width:8%;background:var(--color-background-danger)"></div></div>
          <div class="fib-price">1.08900</div>
          <div class="fib-role"><span class="badge badge-red" style="font-size:10px">Fundo</span></div>
        </div>
        <div style="height:1px;background:var(--color-border-tertiary);margin:10px 0"></div>
        <div class="fib-level">
          <div class="fib-pct" style="color:var(--color-text-success)">Ext.100%</div>
          <div class="fib-bar-wrap"><div class="fib-bar-fill" style="width:100%;background:var(--color-background-success)"></div></div>
          <div class="fib-price" style="color:var(--color-text-success)">1.09500+</div>
          <div class="fib-role"><span class="badge badge-green" style="font-size:10px">TP1</span></div>
        </div>
        <div class="fib-level">
          <div class="fib-pct" style="color:var(--color-text-success)">Ext.161%</div>
          <div class="fib-bar-wrap"><div class="fib-bar-fill" style="width:100%;background:#085041"></div></div>
          <div class="fib-price" style="color:var(--color-text-success)">1.09597</div>
          <div class="fib-role"><span class="badge badge-green" style="font-size:10px">TP2</span></div>
        </div>
      </div>

      <div class="card">
        <div style="font-size:13px;font-weight:500;margin-bottom:10px">Condições de encerramento</div>
        <div class="alert alert-green" style="margin-bottom:8px"><b>Take Profit:</b> Preço atinge extensão 100% ou 161.8% de Fibonacci</div>
        <div class="alert alert-red" style="margin-bottom:8px"><b>Stop Loss:</b> Preço ultrapassa nível 76.4% na direção contrária</div>
        <div class="alert alert-amber"><b>Timeout:</b> Posição aberta há 60 segundos sem atingir TP ou SL</div>
      </div>
    </div>
  </div>
</div>

<!-- SIMULATION -->
<div id="panel-simulation" class="panel">
  <p class="section-title">Exemplo Prático — Conta de $10.000</p>

  <div class="live-sim" style="margin-bottom:1.5rem">
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:12px">
      <div>
        <div style="font-size:12px;color:var(--color-text-secondary);margin-bottom:4px">EUR/USD · M1</div>
        <div style="display:flex;align-items:baseline;gap:8px">
          <span class="price-display" id="live-price">1.09200</span>
          <span class="price-change" id="price-change" style="color:var(--color-text-success)">+0.2 pip</span>
        </div>
      </div>
      <div style="text-align:right">
        <div style="font-size:12px;color:var(--color-text-secondary)">Spread</div>
        <div style="font-size:16px;font-weight:500;font-family:var(--font-mono)">0.3 pip</div>
      </div>
    </div>
    <div class="sim-grid">
      <div class="sim-field">
        <div class="sim-field-label">Risco ($)</div>
        <div class="sim-field-value" style="color:var(--color-text-danger)">$100,00</div>
      </div>
      <div class="sim-field">
        <div class="sim-field-label">Lote calculado</div>
        <div class="sim-field-value">0.10</div>
      </div>
      <div class="sim-field">
        <div class="sim-field-label">Margem req.</div>
        <div class="sim-field-value">$100,00</div>
      </div>
      <div class="sim-field">
        <div class="sim-field-label">Stop Loss</div>
        <div class="sim-field-value" style="color:var(--color-text-danger)">1.09042</div>
      </div>
      <div class="sim-field">
        <div class="sim-field-label">Take Profit</div>
        <div class="sim-field-value" style="color:var(--color-text-success)">1.09500</div>
      </div>
      <div class="sim-field">
        <div class="sim-field-label">R/R Ratio</div>
        <div class="sim-field-value" style="color:var(--color-text-success)">1:1.84</div>
      </div>
    </div>
  </div>

  <div class="card" style="margin-bottom:12px">
    <div style="font-size:13px;font-weight:500;margin-bottom:12px">Passo a passo do cálculo — operação BUY EUR/USD</div>
    <table>
      <thead><tr><th>Etapa</th><th>Fórmula aplicada</th><th>Resultado</th></tr></thead>
      <tbody>
        <tr><td>1. Risco em $</td><td>$10.000 × 1% = $100</td><td style="font-weight:500">$100,00</td></tr>
        <tr><td>2. Swing detectado</td><td>Topo=1.09500 | Fundo=1.08900 | DP=60 pips</td><td>DP = 0.00600</td></tr>
        <tr><td>3. Entrada (50% Fib)</td><td>1.09500 − (0.00600 × 0.50)</td><td style="font-weight:500">1.09200</td></tr>
        <tr><td>4. Stop Loss (76.4%)</td><td>1.09500 − (0.00600 × 0.764)</td><td style="color:var(--color-text-danger);font-weight:500">1.09042</td></tr>
        <tr><td>5. SL em pips</td><td>|1.09200 − 1.09042| ÷ 0.0001</td><td>15,8 pips</td></tr>
        <tr><td>6. Pip value (micro)</td><td>1 microlote = $0,10/pip</td><td>$0,10</td></tr>
        <tr><td>7. Lote ideal</td><td>$100 ÷ (15,8 × $0,10)</td><td style="font-weight:500">6,33 → 6 microlotes</td></tr>
        <tr><td>8. Risco real</td><td>6 × 15,8 × $0,10</td><td>$9,48 <span class="badge badge-green">OK</span></td></tr>
        <tr><td>9. Take Profit (ext.100%)</td><td>1.09500 + 0.00600</td><td style="color:var(--color-text-success);font-weight:500">1.09500</td></tr>
        <tr><td>10. TP em pips</td><td>|1.09500 − 1.09200|</td><td>30 pips</td></tr>
        <tr><td>11. Ganho potencial</td><td>6 × 30 × $0,10</td><td style="color:var(--color-text-success);font-weight:500">$18,00</td></tr>
        <tr><td>12. R/R Ratio</td><td>$18,00 ÷ $9,48</td><td style="font-weight:500">1 : 1.90 ✓</td></tr>
        <tr><td>13. Margem</td><td>(0.06 × 100.000) ÷ 100</td><td>$60,00</td></tr>
      </tbody>
    </table>
  </div>

  <div class="grid2">
    <div class="card">
      <div style="font-size:13px;font-weight:500;margin-bottom:10px">Expectância com 100 trades</div>
      <div class="formula-box">
        <div class="formula">WinRate=55% | AvgWin=$18 | AvgLoss=$9,48</div>
        <div class="desc">E = (0.55 × $18) − (0.45 × $9,48) = $9,90 − $4,27 = <b>+$5,63/trade</b></div>
      </div>
      <div class="formula-box">
        <div class="formula">PF = (55 × $18) / (45 × $9,48)</div>
        <div class="desc">= $990 / $426,60 = <b>2.32</b> — excelente (meta mínima: 1.3)</div>
      </div>
      <div class="formula-box">
        <div class="formula">Payoff = $18 / $9,48 = 1.90</div>
        <div class="desc">Para ser lucrativo com Payoff=1.90 basta WinRate > 34.5%</div>
      </div>
    </div>
    <div class="card">
      <div style="font-size:13px;font-weight:500;margin-bottom:10px">Limites de segurança</div>
      <div style="margin-bottom:10px">
        <div style="display:flex;justify-content:space-between;font-size:12px;margin-bottom:4px">
          <span>Risco por trade</span><span style="font-weight:500">1% de $10.000</span>
        </div>
        <div class="risk-bar"><div class="risk-fill" style="width:10%;background:#1D9E75"></div></div>
        <div style="font-size:11px;color:var(--color-text-tertiary)">$100 de $10.000</div>
      </div>
      <div style="margin-bottom:10px">
        <div style="display:flex;justify-content:space-between;font-size:12px;margin-bottom:4px">
          <span>Drawdown diário máx.</span><span style="font-weight:500">3% de $10.000</span>
        </div>
        <div class="risk-bar"><div class="risk-fill" style="width:30%;background:#EF9F27"></div></div>
        <div style="font-size:11px;color:var(--color-text-tertiary)">$300 — agente para automaticamente</div>
      </div>
      <div>
        <div style="display:flex;justify-content:space-between;font-size:12px;margin-bottom:4px">
          <span>Margem utilizada (ex.)</span><span style="font-weight:500">0,6% da conta</span>
        </div>
        <div class="risk-bar"><div class="risk-fill" style="width:6%;background:#3B8BD4"></div></div>
        <div style="font-size:11px;color:var(--color-text-tertiary)">$60 em uso de $10.000</div>
      </div>
    </div>
  </div>
</div>

<!-- RISKS -->
<div id="panel-risks" class="panel">
  <p class="section-title">Riscos, Limitações e Mitigações</p>

  <div class="grid2">
    <div>
      <div style="font-size:13px;font-weight:500;margin-bottom:10px">Riscos técnicos</div>
      <div class="alert alert-red"><b>Latência:</b> Scalping de 1 min é extremamente sensível a latência. Requer VPS co-localizado próximo ao servidor da corretora. Latência &gt;200ms pode tornar o sistema inviável.</div>
      <div class="alert alert-red"><b>Slippage:</b> O preço de execução pode diferir do preço de decisão. Em mercados voláteis (notícias), o slippage pode superar o stop loss planejado.</div>
      <div class="alert alert-amber"><b>Spread variável:</b> O spread em horários de baixa liquidez pode exceder o take profit do trade. Filtrar horários: operar apenas em sessões de Londres e Nova York.</div>
      <div class="alert alert-amber"><b>Falha de conexão:</b> Desconexão durante operação aberta. Implementar reconexão automática e posição de emergência via API REST de fallback.</div>
    </div>
    <div>
      <div style="font-size:13px;font-weight:500;margin-bottom:10px">Riscos de mercado e modelo</div>
      <div class="alert alert-red"><b>Overfitting:</b> Estratégia de Fibonacci funciona em mercados com retração. Em tendências fortes ou laterais erráticas, o modelo falha sistematicamente.</div>
      <div class="alert alert-red"><b>Eventos macro:</b> NFP, decisões de juros, discursos do Fed/BCE podem criar gaps de preço que invalidam todos os cálculos de risco instantaneamente.</div>
      <div class="alert alert-amber"><b>Custos ocultos:</b> Spread + comissão por trade. Para 50 trades/dia × $1 de spread = $50/dia de custo fixo. A expectância positiva deve superar este custo.</div>
      <div class="alert alert-green"><b>Mitigação recomendada:</b> Parar automático às 8h antes de releases econômicos. Usar calendário econômico via API (ex: Forex Factory). Drawdown de 3%/dia desliga o agente.</div>
    </div>
  </div>

  <div class="card" style="margin-top:4px">
    <div style="font-size:13px;font-weight:500;margin-bottom:10px">Aviso legal e operacional</div>
    <p style="font-size:13px;color:var(--color-text-secondary);line-height:1.7">Trading automatizado de Forex envolve risco substancial de perda de capital. Sistemas de scalping são particularmente suscetíveis a condições de mercado adversas, falhas técnicas e custos de transação. Este projeto é de natureza educacional e técnica. Antes de operar capital real, recomenda-se: (1) testar em conta demo por no mínimo 3 meses, (2) analisar pelo menos 500 trades simulados, (3) verificar conformidade regulatória com a CVM/Banco Central no Brasil. Nenhum sistema automatizado elimina o risco inerente ao mercado de câmbio.</p>
  </div>
</div>

</div>

<script>
function showPanel(name) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('panel-' + name).classList.add('active');
  event.target.classList.add('active');
}

// Simulação de variação de preço
let basePrice = 1.09200;
setInterval(() => {
  const delta = (Math.random() - 0.5) * 0.0002;
  basePrice = Math.max(1.09050, Math.min(1.09450, basePrice + delta));
  const el = document.getElementById('live-price');
  const ch = document.getElementById('price-change');
  if (el) {
    el.textContent = basePrice.toFixed(5);
    const pips = (delta * 10000).toFixed(1);
    ch.textContent = (delta >= 0 ? '+' : '') + pips + ' pip';
    ch.style.color = delta >= 0 ? 'var(--color-text-success)' : 'var(--color-text-danger)';
  }
}, 800);
</script>
</body>
</html> 

:root {
  --bg: #0f1115;
  --card: #181c23;
  --card-soft: #1f2430;
  --border: #2a2f3a;
  --text: #e6e9ef;
  --text-soft: #aab1c3;
  --primary: #3b82f6;
  --success: #22c55e;
  --danger: #ef4444;
  --warning: #f59e0b;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Inter', sans-serif;
  background: linear-gradient(135deg, #0f1115, #151922);
  color: var(--text);
}

/* CONTAINER */
.container {
  max-width: 1200px;
  margin: auto;
  padding: 2rem 1.2rem;
}

/* TABS */
.tabs {
  display: flex;
  gap: 8px;
  margin-bottom: 2rem;
  flex-wrap: wrap;
}

.tab {
  padding: 8px 16px;
  border-radius: 999px;
  background: var(--card-soft);
  border: 1px solid var(--border);
  color: var(--text-soft);
  cursor: pointer;
  transition: all .25s ease;
}

.tab:hover {
  background: #2a2f3a;
  transform: translateY(-1px);
}

.tab.active {
  background: var(--primary);
  color: white;
  border-color: transparent;
  box-shadow: 0 4px 12px rgba(59,130,246,0.3);
}

/* CARDS */
.card {
  background: var(--card);
  border-radius: 14px;
  padding: 1.4rem;
  border: 1px solid var(--border);
  box-shadow: 0 6px 20px rgba(0,0,0,0.25);
  transition: 0.25s;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 28px rgba(0,0,0,0.35);
}

/* METRIC */
.metric-card {
  background: var(--card-soft);
  border-radius: 12px;
  padding: 1rem;
  transition: 0.25s;
}

.metric-card:hover {
  transform: scale(1.03);
}

.metric-label {
  font-size: 12px;
  color: var(--text-soft);
}

.metric-value {
  font-size: 24px;
  font-weight: 600;
  margin-top: 4px;
}

/* GRID */
.grid2 {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 16px;
}

.grid4 {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 14px;
}

/* BADGES */
.badge {
  padding: 4px 10px;
  border-radius: 999px;
  font-size: 11px;
  font-weight: 500;
}

.badge-blue { background: rgba(59,130,246,0.2); color: #60a5fa; }
.badge-green { background: rgba(34,197,94,0.2); color: #4ade80; }
.badge-red { background: rgba(239,68,68,0.2); color: #f87171; }
.badge-amber { background: rgba(245,158,11,0.2); color: #fbbf24; }

/* TITLES */
.section-title {
  font-size: 18px;
  margin-bottom: 1.2rem;
  font-weight: 600;
}

/* TABLE */
table {
  width: 100%;
  border-collapse: collapse;
}

th {
  font-size: 11px;
  color: var(--text-soft);
  text-transform: uppercase;
  padding: 10px;
  border-bottom: 1px solid var(--border);
}

td {
  padding: 10px;
  border-bottom: 1px solid var(--border);
}

/* CODE */
.code-block {
  background: #0d1117;
  border-radius: 10px;
  padding: 14px;
  font-size: 12px;
  overflow-x: auto;
  font-family: monospace;
}

/* TRANSITIONS */
.panel {
  display: none;
  animation: fade .25s ease;
}

.panel.active {
  display: block;
}

@keyframes fade {
  from { opacity: 0; transform: translateY(5px); }
  to { opacity: 1; transform: translateY(0); }
}
