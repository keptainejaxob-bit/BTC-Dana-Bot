import ccxt
import pandas as pd
import numpy as np
import time
import os
from datetime import datetime

# BTC Dana API Keys (Replit Secrets se)
API_KEY = os.getenv('API_KEY')
API_SECRET = os.getenv('API_SECRET')

# BTC Dana Exchange
exchange = ccxt.btcdana({
    'apiKey': API_KEY,
    'secret': API_SECRET,
    'enableRateLimit': True,
    'sandbox': True,  # Demo mode ON
})

SYMBOL = 'BTC/USDT'
TIMEFRAME = '5m'
STOP_LOSS_PCT = 0.05
TAKE_PROFIT_PCT = 0.10

# Track buy price (simple file storage)
BUY_PRICES_FILE = 'buy_prices.txt'

def save_buy_price(amount, price):
    with open(BUY_PRICES_FILE, 'a') as f:
        f.write(f"{datetime.now()}: {amount} BTC at {price}
")

def get_latest_buy_price():
    try:
        with open(BUY_PRICES_FILE, 'r') as f:
            lines = f.readlines()
            if lines:
                last_line = lines[-1]
                return float(last_line.split('at ')[1].strip())
    except:
        return None
    return None

def simple_strategy(df):
    """Simple EMA + RSI strategy (no AI for demo)"""
    df['EMA_20'] = df['close'].ewm(span=20).mean()
    df['EMA_50'] = df['close'].ewm(span=50).mean()
    
    # RSI calculation
    delta = df['close'].diff()
    gain = (delta.where(delta > 0, 0)).rolling(14).mean()
    loss = (-delta.where(delta < 0, 0)).rolling(14).mean()
    rs = gain / loss
    rsi = 100 - (100 / (1 + rs))
    
    current_ema20 = df['EMA_20'].iloc[-1]
    current_ema50 = df['EMA_50'].iloc[-1]
    current_rsi = rsi.iloc[-1]
    current_price = df['close'].iloc[-1]
    
    return {
        'price': current_price,
        'rsi': current_rsi,
        'signal': 'BUY' if (current_ema20 > current_ema50 and current_rsi < 30) else 
                 'SELL' if (current_ema20 < current_ema50 and current_rsi > 70) else 'HOLD'
    }

def trade():
    try:
        # Get balance
        balance = exchange.fetch_balance()
        btc_balance = balance.get('BTC', {}).get('free', 0)
        usdt_balance = balance.get('USDT', {}).get('free', 0)
        
        print(f"BTC: {btc_balance:.6f}, USDT: {usdt_balance:.2f}")
        
        # Fetch OHLCV data
        ohlcv = exchange.fetch_ohlcv(SYMBOL, TIMEFRAME, limit=100)
        df = pd.DataFrame(ohlcv, columns=['timestamp', 'open', 'high', 'low', 'close', 'volume'])
        
        # Strategy signal
        signals = simple_strategy(df)
        current_price = signals['price']
        signal = signals['signal']
        
        print(f"Price: ${current_price:.2f}, RSI: {signals['rsi']:.1f}, Signal: {signal}")
        
        # BUY Logic (only if enough balance)
        if signal == 'BUY' and usdt_balance > 5:  # Min $5
            amount = 5 / current_price  # $5 worth
            # exchange.create_market_buy_order(SYMBOL, amount)  # COMMENTED FOR SAFETY
            print(f"🟢 WOULD BUY {amount:.6f} BTC at ${current_price:.2f}")
            # save_buy_price(amount, current_price)
        
        # SELL Logic
        elif signal == 'SELL' and btc_balance > 0.0001:
            # exchange.create_market_sell_order(SYMBOL, btc_balance)  # COMMENTED FOR SAFETY
            print(f"🔴 WOULD SELL {btc_balance:.6f} BTC at ${current_price:.2f}")
        
        # Stop-loss check
        buy_price = get_latest_buy_price()
        if buy_price and current_price <= buy_price * (1 - STOP_LOSS_PCT):
            print("🛑 STOP LOSS TRIGGERED!")
        
    except Exception as e:
        print(f"Error: {e}")

# Main Loop (Safe Demo Mode)
print("🚀 BTC Dana Bot Starting (DEMO MODE - No Real Trades)")
while True:
    trade()
    print("⏳ Sleeping 5 minutes...
")
    time.sleep(300)
