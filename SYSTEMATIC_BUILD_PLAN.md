# ICT PRO EA - SYSTEMATIC INCREMENTAL BUILD
**Complete From-Scratch Development Plan**
**Each Phase = Working EA + ZIP Deliverable**

---

## 🎯 BUILD PHILOSOPHY

### **Key Principles**
1. ✅ Each phase delivers WORKING, COMPILABLE EA
2. ✅ Main EA present from Phase 1, grows each phase
3. ✅ HUD built incrementally (only show what exists)
4. ✅ Filters BEFORE models (prevent bad trades early)
5. ✅ Safety FIRST, features second
6. ✅ Test each phase before proceeding
7. ✅ ZIP deliverable with full structure each time

### **Why This Order?**
- Phase 1-3: Foundation (can't trade without this)
- Phase 4: Filters (block bad conditions BEFORE trying to trade)
- Phase 5-6: Analysis (understand market BEFORE trading)
- Phase 7: Safety (protect positions BEFORE taking them)
- Phase 8: FIRST WORKING TRADER (ICT2022 only)
- Phase 9-10: Enhancement (add sophistication)

---

## 🚨 CRITICAL ERRORS TO AVOID

### **ERROR LOG FROM DEVELOPMENT**

**Error 1: Virtual SL/TP Missing**
```
Symptom: Position ran to -$1,956 loss instead of -$150
Root Cause: No virtual SL/TP protection during MT5 tester data gaps
Test Case: July 10, 2025 - Data gap 12:55-23:59
Evidence: Price 1.17435, SL was 1.17299, never triggered
Impact: DANGEROUS - Can cause huge losses in live trading
Fix: Implemented in Phase 7
```

**Error 2: IsMarketOpen() Logic Bug**
```
Symptom: "Market closed" spam errors (6+ times)
Root Cause: Compared two frozen timestamps (both 0 difference)
Bad Code: if(currentTime - tick.time > 5) return false;
Issue: During gaps, BOTH are frozen at same value
Fix: Track if tick.time ADVANCES between calls
Implemented: Phase 1
```

**Error 3: OrderCheck() Misuse**
```
Symptom: Missed market closed detection
Root Cause: Only checked retcode when OrderCheck returned FALSE
Issue: OrderCheck returns TRUE for valid format, even if market closed
Fix: Don't use OrderCheck for market state detection
Implemented: Phase 1 (removed from IsMarketOpen)
```

**Error 4: Compilation Errors**
```
Error: wrong parameters count, 1 passed, but 2 requires
Cause: Function signature mismatch
Fix: Always match exact signature

Error: return value of 'OrderSend' should be checked
Cause: bool sent = OrderSend() not stored
Fix: ALWAYS check OrderSend return value

Error: Missing enum value EXIT_VIRTUAL_SLTP
Cause: Used enum value before defining it
Fix: Define ALL enums upfront in Phase 1
```

**Error 5: Pointer Issues**
```
Error: Access violation
Cause: Pointer used without NULL check
Fix: ALWAYS initialize to NULL, ALWAYS check before use
```

**Error 6: Static Variable Scope**
```
Issue: Static variables in functions retain values
Cause: Forgot that static persists between calls
Fix: Document when using static, reset when needed
```

---

## 📦 PHASE 1: FOUNDATION + SKELETON EA
**Duration:** 2-3 hours  
**Deliverable:** Working EA skeleton that compiles and initializes

### **Files to Create**

```
ICT_Pro_EA_Phase1/
├── Experts/
│   └── ICT_Pro_EA.mq5              (Main EA - skeleton)
│
└── Include/
    └── ICT_Pro/
        ├── Common.mqh              (Logging, utilities)
        ├── Enums.mqh              (ALL enums defined)
        └── Core/
            ├── BrokerAdapter.mqh   (FIXED IsMarketOpen!)
            └── HUD.mqh            (Basic status display)
```

### **Common.mqh**
```cpp
#property strict

// Global logging control
bool g_enableLogging = true;

// Safe print macro
#define SafePrint(msg) if(g_enableLogging) Print(msg)

// Pip conversion
double PipsToPrice(string symbol, double pips)
{
   double point = SymbolInfoDouble(symbol, SYMBOL_POINT);
   int digits = (int)SymbolInfoInteger(symbol, SYMBOL_DIGITS);
   double multiplier = (digits == 3 || digits == 5) ? 10.0 : 1.0;
   return pips * point * multiplier;
}

double PriceToPips(string symbol, double price)
{
   double point = SymbolInfoDouble(symbol, SYMBOL_POINT);
   int digits = (int)SymbolInfoInteger(symbol, SYMBOL_DIGITS);
   double multiplier = (digits == 3 || digits == 5) ? 10.0 : 1.0;
   return price / (point * multiplier);
}
```

### **Enums.mqh**
```cpp
#property strict

// Market structure
enum ENUM_STRUCTURE_TYPE { STRUCTURE_NONE, STRUCTURE_BOS, STRUCTURE_CHOCH, STRUCTURE_MSS };

// Bias
enum ENUM_BIAS { BIAS_NEUTRAL = 0, BIAS_BULLISH, BIAS_BEARISH };

// Exit reasons (COMPLETE from start!)
enum ENUM_EXIT_REASON
{
   EXIT_NONE = 0,
   EXIT_TP_HIT,
   EXIT_SL_HIT,
   EXIT_VIRTUAL_SLTP,        // ← CRITICAL: Defined from start
   EXIT_BREAKEVEN,
   EXIT_OPPOSITE_MSS,
   EXIT_SESSION_END,
   EXIT_MAX_HOLD_TIME,
   EXIT_MANUAL,
   EXIT_EMERGENCY
};

// Trade result
enum ENUM_TRADE_RESULT { TRADE_NONE, TRADE_WIN, TRADE_LOSS, TRADE_BREAKEVEN };

// Session
enum ENUM_SESSION { SESSION_NONE, SESSION_ASIA, SESSION_LONDON, SESSION_NY_AM, SESSION_NY_PM };
```

### **BrokerAdapter.mqh**
```cpp
#property strict
#include "../Common.mqh"

class CBrokerAdapter
{
private:
   string m_symbol;
   datetime m_lastMarketClosedCheck;
   bool m_marketWasClosed;

public:
   CBrokerAdapter() : m_symbol(_Symbol), m_lastMarketClosedCheck(0), m_marketWasClosed(false) {}
   
   void Init(string symbol) { m_symbol = symbol; }
   
   // CRITICAL: FIXED IsMarketOpen with tick advancement check
   bool IsMarketOpen()
   {
      datetime currentTime = TimeCurrent();
      
      // Quick cache (5 second)
      if(m_marketWasClosed && (currentTime - m_lastMarketClosedCheck) < 5)
      {
         return false;
      }
      
      // ═══════════════════════════════════════════════════════════
      // TESTER: Check if tick data is ADVANCING (not frozen)
      // ═══════════════════════════════════════════════════════════
      if(MQLInfoInteger(MQL_TESTER))
      {
         static datetime lastTickTime = 0;
         static int unchangedCount = 0;
         
         MqlTick tick;
         if(!SymbolInfoTick(m_symbol, tick))
         {
            m_marketWasClosed = true;
            m_lastMarketClosedCheck = currentTime;
            SafePrint("❌ BLOCKED: No tick data");
            return false;
         }
         
         // Check if tick.time is FROZEN (not advancing)
         if(tick.time == lastTickTime && lastTickTime > 0)
         {
            unchangedCount++;
            
            // Frozen for 3+ consecutive checks = DATA GAP
            if(unchangedCount >= 3)
            {
               m_marketWasClosed = true;
               m_lastMarketClosedCheck = currentTime;
               SafePrint(StringFormat("❌ BLOCKED: Data gap - Tick frozen at %s", 
                        TimeToString(tick.time)));
               return false;
            }
         }
         else
         {
            // Tick is advancing - market has data
            unchangedCount = 0;
            lastTickTime = tick.time;
         }
      }
      
      // Basic checks
      if(!TerminalInfoInteger(TERMINAL_TRADE_ALLOWED)) return false;
      if(!MQLInfoInteger(MQL_TRADE_ALLOWED)) return false;
      
      MqlDateTime dt;
      TimeToStruct(currentTime, dt);
      if(dt.day_of_week == 0 || dt.day_of_week == 6) return false;
      
      double bid = SymbolInfoDouble(m_symbol, SYMBOL_BID);
      double ask = SymbolInfoDouble(m_symbol, SYMBOL_ASK);
      if(bid <= 0 || ask <= 0) return false;
      
      m_marketWasClosed = false;
      return true;
   }
   
   double GetBid() { return SymbolInfoDouble(m_symbol, SYMBOL_BID); }
   double GetAsk() { return SymbolInfoDouble(m_symbol, SYMBOL_ASK); }
   double GetSpread() { return GetAsk() - GetBid(); }
   int GetDigits() { return (int)SymbolInfoInteger(m_symbol, SYMBOL_DIGITS); }
};
```

### **HUD.mqh (Phase 1 - Basic Only)**
```cpp
#property strict
#include "../Common.mqh"

class CHUD
{
private:
   bool m_enabled;
   string m_labelPrefix;

public:
   CHUD() : m_enabled(true), m_labelPrefix("ICT_HUD_") {}
   
   bool Init(bool enabled)
   {
      m_enabled = enabled;
      if(m_enabled) CreateLabels();
      return true;
   }
   
   void CreateLabels()
   {
      // Phase 1: Just status
      CreateLabel("Status", 10, 20, "ICT Pro EA v1.0", clrLime, 10);
      CreateLabel("Phase", 10, 40, "Phase: 1 - Foundation", clrWhite, 9);
   }
   
   void Update(string status)
   {
      if(!m_enabled) return;
      UpdateLabel("Status", status);
   }
   
   void Cleanup()
   {
      ObjectsDeleteAll(0, m_labelPrefix);
   }

private:
   void CreateLabel(string name, int x, int y, string text, color clr, int size)
   {
      string objName = m_labelPrefix + name;
      ObjectCreate(0, objName, OBJ_LABEL, 0, 0, 0);
      ObjectSetInteger(0, objName, OBJPROP_CORNER, CORNER_LEFT_TOP);
      ObjectSetInteger(0, objName, OBJPROP_XDISTANCE, x);
      ObjectSetInteger(0, objName, OBJPROP_YDISTANCE, y);
      ObjectSetString(0, objName, OBJPROP_TEXT, text);
      ObjectSetInteger(0, objName, OBJPROP_COLOR, clr);
      ObjectSetInteger(0, objName, OBJPROP_FONTSIZE, size);
   }
   
   void UpdateLabel(string name, string text)
   {
      string objName = m_labelPrefix + name;
      if(ObjectFind(0, objName) >= 0)
      {
         ObjectSetString(0, objName, OBJPROP_TEXT, text);
      }
   }
};
```

### **ICT_Pro_EA.mq5 (Phase 1 - Skeleton)**
```cpp
#property copyright "ICT Pro EA"
#property version   "1.00"
#property strict

#include <ICT_Pro/Common.mqh>
#include <ICT_Pro/Enums.mqh>
#include <ICT_Pro/Core/BrokerAdapter.mqh>
#include <ICT_Pro/Core/HUD.mqh>

// Inputs
input bool INP_Enable_Logging = true;
input bool INP_Enable_HUD = true;

// Global objects
CBrokerAdapter* g_broker = NULL;
CHUD* g_hud = NULL;

//+------------------------------------------------------------------+
int OnInit()
{
   Print("═══════════════════════════════════════════════════════════");
   Print("  ICT PRO EA - PHASE 1");
   Print("  Initializing Foundation...");
   Print("═══════════════════════════════════════════════════════════");
   
   g_enableLogging = INP_Enable_Logging;
   
   // Initialize broker adapter
   g_broker = new CBrokerAdapter();
   g_broker.Init(_Symbol);
   SafePrint("✓ Broker adapter initialized");
   
   // Initialize HUD
   g_hud = new CHUD();
   g_hud.Init(INP_Enable_HUD);
   SafePrint("✓ HUD initialized");
   
   Print("═══════════════════════════════════════════════════════════");
   Print("  PHASE 1 INITIALIZED SUCCESSFULLY");
   Print("═══════════════════════════════════════════════════════════");
   
   return INIT_SUCCEEDED;
}

//+------------------------------------------------------------------+
void OnDeinit(const int reason)
{
   SafePrint("Shutting down...");
   
   if(g_hud != NULL)
   {
      g_hud.Cleanup();
      delete g_hud;
      g_hud = NULL;
   }
   
   if(g_broker != NULL)
   {
      delete g_broker;
      g_broker = NULL;
   }
   
   SafePrint("Shutdown complete");
}

//+------------------------------------------------------------------+
void OnTick()
{
   // Phase 1: Just test IsMarketOpen and update HUD
   static datetime lastCheck = 0;
   datetime currentTime = TimeCurrent();
   
   // Check every 5 seconds
   if(currentTime - lastCheck >= 5)
   {
      bool marketOpen = g_broker.IsMarketOpen();
      string status = marketOpen ? "Market: OPEN" : "Market: CLOSED";
      
      if(g_hud != NULL)
      {
         g_hud.Update(status);
      }
      
      lastCheck = currentTime;
   }
}
//+------------------------------------------------------------------+
```

### **Phase 1 Deliverable**
```
ICT_Pro_EA_Phase1.zip containing:
├── README.txt                  (What's in this phase)
├── TESTING.txt                (How to test)
├── Experts/
│   └── ICT_Pro_EA.mq5
└── Include/
    └── ICT_Pro/
        ├── Common.mqh
        ├── Enums.mqh
        └── Core/
            ├── BrokerAdapter.mqh
            └── HUD.mqh
```

### **Phase 1 Testing**
```
1. Compile: 0 errors, 0 warnings
2. Load on chart: Should initialize
3. HUD appears: Shows "Market: OPEN" or "Market: CLOSED"
4. Test July 9-11, 2025: Should show "Market: CLOSED" during gap
5. Log should show: "❌ BLOCKED: Data gap" messages
```

### **Phase 1 Success Criteria**
- ✅ Compiles cleanly
- ✅ HUD displays
- ✅ IsMarketOpen() detects data gaps
- ✅ No "Market closed" spam
- ✅ Clean initialization/shutdown

---

## 📦 PHASE 2: TIME SYSTEM
**Duration:** 3-4 hours  
**Deliverable:** EA with session detection and time management

### **New Files**
```
└── Include/ICT_Pro/Time/
    ├── TimeManager.mqh      (NY time conversion)
    ├── KillZones.mqh        (Session detection)
    └── SessionManager.mqh   (Active session tracking)
```

### **TimeManager.mqh**
```cpp
class CTimeManager
{
private:
   int m_brokerGMTOffset;
   bool m_autoDST;
   
public:
   datetime GetNYTime(datetime brokerTime)
   {
      // Convert broker → GMT → NY
      // Handle DST (US rules)
      // Return NY time
   }
   
   bool IsFridayCutoff(datetime nyTime)
   {
      // Check if Friday 15:00+ NY
   }
   
   string GetCurrentSession(datetime nyTime)
   {
      // Return session name
   }
};
```

### **KillZones.mqh**
```cpp
class CKillZones
{
public:
   bool IsAsiaSession(datetime nyTime);
   bool IsLondonSession(datetime nyTime);
   bool IsNYAMSession(datetime nyTime);
   bool IsNYPMSession(datetime nyTime);
   
   ENUM_SESSION GetActiveSession(datetime nyTime);
};
```

### **HUD Update (Phase 2)**
```cpp
// Add to HUD:
- Current time (Broker/NY)
- Active session
- Session countdown
```

### **Main EA Update (Phase 2)**
```cpp
// OnInit: Add time system
CTimeManager* g_time = NULL;
CKillZones* g_sessions = NULL;

// OnTick: Show session info
```

### **Phase 2 Testing**
- ✅ Shows correct NY time
- ✅ Detects sessions correctly
- ✅ HUD shows active session
- ✅ Friday cutoff works

---

## 📦 PHASE 3: RISK & SAFETY
**Duration:** 3-4 hours  
**Deliverable:** EA with position sizing and prop firm protection

### **New Files**
```
└── Include/ICT_Pro/Risk/
    ├── RiskManager.mqh        (Position sizing)
    └── PropFirmSafety.mqh     (Daily limits, cooldowns)
```

### **RiskManager.mqh**
```cpp
class CRiskManager
{
public:
   double CalculateLotSize(double riskPercent, double slPips)
   {
      // Account balance
      // Risk amount
      // Calculate lot size based on SL
   }
   
   bool ValidateRisk(double lots, double slPips)
   {
      // Check max lot size
      // Check min/max SL pips
      // Check risk:reward ratio
   }
};
```

### **PropFirmSafety.mqh**
```cpp
class CPropFirmSafety
{
private:
   double m_maxDailyLoss;
   double m_maxDailyProfit;
   int m_maxTradesPerDay;
   int m_todayTrades;
   double m_todayPL;
   datetime m_lastTradeTime;
   int m_cooldownMinutes;
   
public:
   bool CanTrade()
   {
      // Check daily loss limit
      // Check daily profit limit
      // Check max trades
      // Check cooldown
   }
   
   void OnTradeClose(double profit, ENUM_TRADE_RESULT result)
   {
      m_todayPL += profit;
      m_todayTrades++;
      
      // Set cooldown based on result
      if(result == TRADE_WIN) m_cooldownMinutes = 30;
      if(result == TRADE_LOSS) m_cooldownMinutes = 60;
      
      m_lastTradeTime = TimeCurrent();
   }
   
   void OnNewDay()
   {
      m_todayTrades = 0;
      m_todayPL = 0;
      m_cooldownMinutes = 0;
   }
};
```

### **HUD Update (Phase 3)**
```cpp
// Add to HUD:
- Risk per trade (%)
- Today's P/L
- Trades today / Max
- Cooldown time remaining
- Daily limits status (red if close)
```

### **Main EA Update (Phase 3)**
```cpp
// OnInit: Add risk system
CRiskManager* g_risk = NULL;
CPropFirmSafety* g_propSafety = NULL;

// OnTick: Check daily reset, show limits
```

### **Phase 3 Testing**
- ✅ Calculates lot size correctly
- ✅ Daily limits enforced
- ✅ Cooldown works
- ✅ HUD shows risk status

---

## 📦 PHASE 4: FILTERS (Before Models!)
**Duration:** 3-4 hours  
**Deliverable:** EA blocks bad trading conditions

### **New Files**
```
└── Include/ICT_Pro/Filters/
    ├── SpreadFilter.mqh
    ├── VolatilityFilter.mqh
    └── NewsFilter.mqh (optional)
```

### **SpreadFilter.mqh**
```cpp
class CSpreadFilter
{
private:
   double m_maxSpreadPips;
   
public:
   bool IsSpreadOK(string symbol)
   {
      double spread = SymbolInfoInteger(symbol, SYMBOL_SPREAD);
      double spreadPips = spread * Point;
      
      if(spreadPips > m_maxSpreadPips)
      {
         SafePrint(StringFormat("❌ Spread too high: %.1f pips", spreadPips));
         return false;
      }
      
      return true;
   }
};
```

### **VolatilityFilter.mqh**
```cpp
class CVolatilityFilter
{
private:
   int m_atrPeriod;
   double m_minATRPips;
   double m_maxATRPips;
   
public:
   bool IsVolatilityOK(string symbol, ENUM_TIMEFRAMES tf)
   {
      // Calculate ATR
      // Check min/max bounds
      // Return true if OK
   }
};
```

### **HUD Update (Phase 4)**
```cpp
// Add to HUD:
- Spread status (green/red)
- ATR value
- News upcoming (if enabled)
- Overall filter status
```

### **Main EA Update (Phase 4)**
```cpp
// Add filter checks
bool CanTrade()
{
   if(!g_propSafety.CanTrade()) return false;
   if(!g_spreadFilter.IsSpreadOK()) return false;
   if(!g_volatilityFilter.IsVolatilityOK()) return false;
   return true;
}
```

### **Phase 4 Testing**
- ✅ Blocks on high spread
- ✅ Blocks on extreme volatility
- ✅ HUD shows filter status
- ✅ Logs filter blocks

---

## 📦 PHASE 5: MARKET STRUCTURE
**Duration:** 4-5 hours  
**Deliverable:** EA detects market structure and bias

### **New Files**
```
└── Include/ICT_Pro/Structure/
    ├── StructureDetector.mqh
    ├── BiasAnalyzer.mqh
    └── DisplacementDetector.mqh
```

### **StructureDetector.mqh**
```cpp
class CStructureDetector
{
public:
   bool DetectBOS(ENUM_TIMEFRAMES tf);
   bool DetectCHoCH(ENUM_TIMEFRAMES tf);
   bool DetectMSS(ENUM_TIMEFRAMES tf);
   
   double GetLastSwingHigh(ENUM_TIMEFRAMES tf);
   double GetLastSwingLow(ENUM_TIMEFRAMES tf);
};
```

### **BiasAnalyzer.mqh**
```cpp
class CBiasAnalyzer
{
public:
   ENUM_BIAS GetDailyBias()
   {
      // Analyze H4/Daily structure
      // Return BULLISH, BEARISH, or NEUTRAL
   }
   
   int GetBiasStrength()
   {
      // 0-100 strength rating
   }
};
```

### **HUD Update (Phase 5)**
```cpp
// Add to HUD:
- Current bias (BULLISH/BEARISH/NEUTRAL in color)
- Last structure event (BOS/CHoCH/MSS)
- Structure timeframe
- Bias strength bar
```

### **Main EA Update (Phase 5)**
```cpp
// OnTick: Update structure
g_structure.Update();
g_bias.Update();

// Show in HUD
```

### **Phase 5 Testing**
- ✅ Detects swing highs/lows
- ✅ Identifies BOS/CHoCH
- ✅ Bias matches market state
- ✅ HUD shows structure

---

## 📦 PHASE 6: LIQUIDITY & PD ARRAYS
**Duration:** 5-6 hours  
**Deliverable:** EA identifies liquidity pools and price delivery zones

### **New Files**
```
└── Include/ICT_Pro/PriceDelivery/
    ├── LiquidityAnalyzer.mqh
    ├── FairValueGap.mqh
    ├── OrderBlock.mqh
    ├── BreakerBlock.mqh
    └── PremiumDiscount.mqh
```

### **LiquidityAnalyzer.mqh**
```cpp
class CLiquidityAnalyzer
{
public:
   void DetectEqualHighs();
   void DetectEqualLows();
   
   bool WasLiquiditySwept(double level, datetime time);
   
   void UpdateLiquidity();
};
```

### **FairValueGap.mqh**
```cpp
class CFairValueGap
{
public:
   struct FVG
   {
      datetime time;
      double high;
      double low;
      bool isBullish;
      int mitigation;  // 0-100%
   };
   
   void DetectFVGs(ENUM_TIMEFRAMES tf);
   FVG GetNearestFVG(bool bullish);
};
```

### **OrderBlock.mqh**
```cpp
class COrderBlock
{
public:
   struct OB
   {
      datetime time;
      double high;
      double low;
      bool isBullish;
      int touches;
   };
   
   void DetectOrderBlocks(ENUM_TIMEFRAMES tf);
   OB GetNearestOB(bool bullish);
};
```

### **HUD Update (Phase 6)**
```cpp
// Add to HUD:
- Active FVGs count
- Nearest OB distance
- Liquidity pools detected
- Current PD zone (Premium/Discount/Equilibrium)
```

### **Main EA Update (Phase 6)**
```cpp
// OnTick: Update PD arrays
g_liquidity.UpdateLiquidity();
g_fvg.DetectFVGs(PERIOD_M15);
g_ob.DetectOrderBlocks(PERIOD_H4);
```

### **Phase 6 Testing**
- ✅ Detects FVGs correctly
- ✅ Identifies OBs
- ✅ Tracks liquidity sweeps
- ✅ PD zones accurate

---

## 📦 PHASE 7: TRADE MANAGEMENT & SAFETY
**Duration:** 4-5 hours  
**Deliverable:** EA can manage positions with VIRTUAL SL/TP protection

### **New Files**
```
└── Include/ICT_Pro/Trading/
    ├── PositionMonitor.mqh     (VIRTUAL SL/TP!)
    ├── TradeManager.mqh
    └── RMultipleManager.mqh
```

### **PositionMonitor.mqh (CRITICAL!)**
```cpp
class CPositionMonitor
{
private:
   CBrokerAdapter* m_broker;
   
public:
   void Update()
   {
      // PRIORITY 1: Virtual SL/TP protection
      CheckVirtualSLTP();
      
      // Then other monitoring
      UpdateStatistics();
   }
   
   // CRITICAL: Virtual SL/TP Protection
   void CheckVirtualSLTP()
   {
      for(int i = PositionsTotal() - 1; i >= 0; i--)
      {
         ulong ticket = PositionGetTicket(i);
         if(!PositionSelectByTicket(ticket)) continue;
         if(PositionGetString(POSITION_SYMBOL) != _Symbol) continue;
         
         long type = PositionGetInteger(POSITION_TYPE);
         double sl = PositionGetDouble(POSITION_SL);
         double tp = PositionGetDouble(POSITION_TP);
         
         double currentPrice = (type == POSITION_TYPE_BUY) ?
                               SymbolInfoDouble(_Symbol, SYMBOL_BID) :
                               SymbolInfoDouble(_Symbol, SYMBOL_ASK);
         
         bool violated = false;
         string reason = "";
         
         // Check SL violation
         if(sl > 0)
         {
            if(type == POSITION_TYPE_BUY && currentPrice <= sl)
            {
               violated = true;
               reason = "Virtual SL Hit";
            }
            else if(type == POSITION_TYPE_SELL && currentPrice >= sl)
            {
               violated = true;
               reason = "Virtual SL Hit";
            }
         }
         
         // Check TP violation
         if(!violated && tp > 0)
         {
            if(type == POSITION_TYPE_BUY && currentPrice >= tp)
            {
               violated = true;
               reason = "Virtual TP Hit";
            }
            else if(type == POSITION_TYPE_SELL && currentPrice <= tp)
            {
               violated = true;
               reason = "Virtual TP Hit";
            }
         }
         
         // FORCE CLOSE if violated
         if(violated)
         {
            SafePrint(StringFormat("🔴 VIRTUAL CLOSE #%I64u - %s at %.5f", 
                     ticket, reason, currentPrice));
            
            MqlTradeRequest request = {};
            MqlTradeResult result = {};
            
            request.action = TRADE_ACTION_DEAL;
            request.position = ticket;
            request.symbol = _Symbol;
            request.volume = PositionGetDouble(POSITION_VOLUME);
            request.type = (type == POSITION_TYPE_BUY) ? ORDER_TYPE_SELL : ORDER_TYPE_BUY;
            request.price = currentPrice;
            request.deviation = 10;
            
            bool sent = OrderSend(request, result);
            
            if(sent && result.retcode == TRADE_RETCODE_DONE)
            {
               SafePrint(StringFormat("✅ Virtual close successful at %.5f", currentPrice));
            }
            else
            {
               SafePrint(StringFormat("❌ Virtual close failed: Code %d", result.retcode));
            }
         }
      }
   }
};
```

### **TradeManager.mqh**
```cpp
class CTradeManager
{
public:
   bool MoveToBreakeven(ulong ticket, double rLevel, double bufferPips);
   bool StartTrailing(ulong ticket, double rLevel, double stepPips);
   bool PartialClose(ulong ticket, int percent);
};
```

### **HUD Update (Phase 7)**
```cpp
// Add to HUD:
- Open positions count
- Current P/L
- Current R multiple
- Position time
- Trailing status
```

### **Main EA Update (Phase 7)**
```cpp
// OnTick: Monitor positions
if(PositionsTotal() > 0)
{
   g_positionMonitor.Update();  // Calls CheckVirtualSLTP()!
   g_tradeManager.Update();
}
```

### **Phase 7 Testing**
```
CRITICAL TEST: July 9-11, 2025
- Open manual position July 9
- Set SL at 1.17299
- Data gap July 10
- Virtual SL should close at 1.17299
- Loss should be ~$150 (NOT $1,956!)
- Log should show: "🔴 VIRTUAL CLOSE"
```

### **Phase 7 Success Criteria**
- ✅ Virtual SL works during data gap
- ✅ Virtual TP works
- ✅ Breakeven moves correctly
- ✅ Trailing works
- ✅ HUD shows position status

---

## 📦 PHASE 8: FIRST WORKING TRADER (ICT2022 Only)
**Duration:** 6-8 hours  
**Deliverable:** COMPLETE TRADING EA - ONE MODEL

### **New Files**
```
└── Include/ICT_Pro/Models/
    ├── BaseModel.mqh
    └── ICT2022Model.mqh
```

### **BaseModel.mqh**
```cpp
class CBaseModel
{
protected:
   string m_name;
   bool m_enabled;
   CBrokerAdapter* m_broker;
   CTimeManager* m_time;
   CStructureDetector* m_structure;
   CBiasAnalyzer* m_bias;
   
public:
   virtual bool CheckEntry() = 0;  // Pure virtual
   
   virtual string GetName() { return m_name; }
   virtual bool IsEnabled() { return m_enabled; }
};
```

### **ICT2022Model.mqh**
```cpp
class CICT2022Model : public CBaseModel
{
public:
   CICT2022Model()
   {
      m_name = "ICT 2022";
      m_enabled = true;
   }
   
   bool CheckEntry() override
   {
      // 1. Check session (London or NY AM)
      if(!IsValidSession()) return false;
      
      // 2. Check bias (H4/Daily)
      ENUM_BIAS bias = m_bias.GetDailyBias();
      if(bias == BIAS_NEUTRAL) return false;
      
      // 3. Check liquidity sweep
      if(!LiquiditySweptRecently()) return false;
      
      // 4. Check MSS on lower TF
      if(!m_structure.DetectMSS(PERIOD_M15)) return false;
      
      // 5. Check for FVG/OB in direction
      if(!HasValidPDArray(bias == BIAS_BULLISH)) return false;
      
      // 6. Check premium/discount
      if(!IsInCorrectZone(bias == BIAS_BULLISH)) return false;
      
      // All checks passed - VALID ENTRY SIGNAL
      return true;
   }
   
private:
   bool IsValidSession()
   {
      ENUM_SESSION session = g_sessions.GetActiveSession();
      return (session == SESSION_LONDON || session == SESSION_NY_AM);
   }
   
   bool LiquiditySweptRecently()
   {
      // Check last 10 bars for sweep
      return true;  // Placeholder
   }
   
   bool HasValidPDArray(bool bullish)
   {
      // Check for FVG or OB in direction
      return true;  // Placeholder
   }
   
   bool IsInCorrectZone(bool bullish)
   {
      // Bullish = discount, Bearish = premium
      return true;  // Placeholder
   }
};
```

### **EntryEngine.mqh**
```cpp
class CEntryEngine
{
private:
   CBrokerAdapter* m_broker;
   CRiskManager* m_risk;
   
public:
   bool ExecuteEntry(bool isBuy, double entry, double sl, double tp)
   {
      // Pre-trade checks
      if(!m_broker.IsMarketOpen())
      {
         SafePrint("❌ Entry blocked: Market closed");
         return false;
      }
      
      // Calculate lot size
      double slPips = MathAbs(entry - sl) / Point / 10;
      double lots = m_risk.CalculateLotSize(1.0, slPips);
      
      // Send order
      MqlTradeRequest request = {};
      MqlTradeResult result = {};
      
      request.action = TRADE_ACTION_DEAL;
      request.symbol = _Symbol;
      request.volume = lots;
      request.type = isBuy ? ORDER_TYPE_BUY : ORDER_TYPE_SELL;
      request.price = isBuy ? SymbolInfoDouble(_Symbol, SYMBOL_ASK) :
                             SymbolInfoDouble(_Symbol, SYMBOL_BID);
      request.sl = sl;
      request.tp = tp;
      request.deviation = 10;
      request.magic = 888777;
      request.comment = "ICT2022";
      
      bool sent = OrderSend(request, result);
      
      if(sent && result.retcode == TRADE_RETCODE_DONE)
      {
         SafePrint(StringFormat("✅ Entry executed: #%I64u at %.5f", 
                  result.order, result.price));
         return true;
      }
      else
      {
         SafePrint(StringFormat("❌ Entry failed: Code %d", result.retcode));
         return false;
      }
   }
};
```

### **HUD Update (Phase 8)**
```cpp
// Add to HUD:
- Model active: ICT2022
- Last signal time
- Entry conditions status
- Trade count today
```

### **Main EA Update (Phase 8)**
```cpp
// OnInit: Add model
CICT2022Model* g_ict2022 = NULL;
CEntryEngine* g_entryEngine = NULL;

// OnTick: Check for entries
if(CanTrade() && PositionsTotal() == 0)
{
   if(g_ict2022.CheckEntry())
   {
      // Calculate entry, SL, TP
      bool isBuy = (g_bias.GetDailyBias() == BIAS_BULLISH);
      double entry = isBuy ? Ask : Bid;
      double sl = CalculateSL(isBuy);
      double tp = CalculateTP(isBuy, entry, sl);
      
      g_entryEngine.ExecuteEntry(isBuy, entry, sl, tp);
   }
}
```

### **Phase 8 Testing**
```
FULL TRADING TEST:
1. Run on EURUSD M5, July 1-31, 2025
2. Should take trades based on ICT2022 logic
3. Should respect filters (spread, volatility)
4. Should respect prop firm limits
5. Virtual SL/TP should protect positions
6. Test data gap period (July 10)
7. Check all trades make sense

Expected Results:
- Some trades taken
- All trades have SL/TP
- Virtual protection works
- No "Market closed" spam
- Prop limits enforced
- HUD shows everything
```

### **Phase 8 Success Criteria**
- ✅ EA takes real trades
- ✅ Follows ICT2022 logic
- ✅ Virtual SL/TP protects
- ✅ Filters block bad trades
- ✅ Prop limits work
- ✅ Compiles cleanly
- ✅ **THIS IS A WORKING TRADING EA!**

---

## 📦 PHASE 9: EXIT ENGINE & SMART EXITS
**Duration:** 3-4 hours  
**Deliverable:** EA with intelligent exit logic

### **New Files**
```
└── Include/ICT_Pro/Trading/
    └── ExitEngine.mqh
```

### **ExitEngine.mqh**
```cpp
class CExitEngine
{
public:
   ENUM_EXIT_REASON CheckExitConditions(ulong ticket)
   {
      if(!PositionSelectByTicket(ticket)) return EXIT_NONE;
      
      // Check opposite MSS
      if(DetectOppositeMSS()) return EXIT_OPPOSITE_MSS;
      
      // Check session end
      if(IsSessionEnding()) return EXIT_SESSION_END;
      
      // Check max hold time
      if(IsMaxHoldTimeReached()) return EXIT_MAX_HOLD_TIME;
      
      // Check Friday cutoff
      if(IsFridayCutoff()) return EXIT_FRIDAY_CUTOFF;
      
      return EXIT_NONE;
   }
   
   bool ExecuteExit(ulong ticket, ENUM_EXIT_REASON reason)
   {
      // Check if can exit
      if(!m_broker.IsMarketOpen()) return false;
      
      // Close position
      MqlTradeRequest request = {};
      MqlTradeResult result = {};
      
      request.action = TRADE_ACTION_DEAL;
      request.position = ticket;
      request.symbol = PositionGetString(POSITION_SYMBOL);
      request.volume = PositionGetDouble(POSITION_VOLUME);
      
      long type = PositionGetInteger(POSITION_TYPE);
      request.type = (type == POSITION_TYPE_BUY) ? ORDER_TYPE_SELL : ORDER_TYPE_BUY;
      request.price = (type == POSITION_TYPE_BUY) ? Bid : Ask;
      request.deviation = 10;
      
      bool sent = OrderSend(request, result);
      
      if(sent && result.retcode == TRADE_RETCODE_DONE)
      {
         SafePrint(StringFormat("✅ Position #%I64u closed: %s", 
                  ticket, EnumToString(reason)));
         return true;
      }
      
      return false;
   }
};
```

### **Main EA Update (Phase 9)**
```cpp
// OnTick: Check exits
if(PositionsTotal() > 0)
{
   for(int i = PositionsTotal()-1; i >= 0; i--)
   {
      ulong ticket = PositionGetTicket(i);
      
      ENUM_EXIT_REASON reason = g_exitEngine.CheckExitConditions(ticket);
      
      if(reason != EXIT_NONE)
      {
         g_exitEngine.ExecuteExit(ticket, reason);
      }
   }
}
```

### **Phase 9 Testing**
- ✅ Exits on opposite structure
- ✅ Exits at session end
- ✅ Exits on max hold time
- ✅ Friday cutoff works

---

## 📦 PHASE 10: ADDITIONAL MODELS (Optional)
**Duration:** 8-10 hours  
**Deliverable:** EA with all 8 trading models

### **New Files**
```
└── Include/ICT_Pro/Models/
    ├── SilverBulletModel.mqh
    ├── VenomModel.mqh
    ├── AMDModel.mqh
    ├── BreakerModel.mqh
    ├── BreadButterModel.mqh
    ├── SniperModel.mqh
    └── SessionDayModel.mqh
```

### **Each Model Structure**
```cpp
class CModelName : public CBaseModel
{
public:
   bool CheckEntry() override
   {
      // Model-specific logic
      // Return true if valid entry
   }
};
```

### **Main EA Update (Phase 10)**
```cpp
// Inputs: Enable/disable each model
input bool INP_Enable_ICT2022 = true;
input bool INP_Enable_SilverBullet = true;
input bool INP_Enable_Venom = false;
// etc...

// OnTick: Check all enabled models
if(g_ict2022.IsEnabled() && g_ict2022.CheckEntry())
{
   // Execute ICT2022 entry
}
else if(g_silverBullet.IsEnabled() && g_silverBullet.CheckEntry())
{
   // Execute Silver Bullet entry
}
// etc...
```

### **HUD Update (Phase 10)**
```cpp
// Add model selector
- Show active model
- Show each model status
- Model priority
```

---

## 📊 DELIVERABLE FORMAT (Every Phase)

### **ZIP Structure**
```
ICT_Pro_EA_PhaseX.zip
├── README.txt              (What's in this phase, what's new)
├── TESTING.txt            (How to test this phase)
├── CHANGELOG.txt          (What changed from last phase)
├── ERRORS_FIXED.txt       (Any bugs fixed)
│
├── Experts/
│   └── ICT_Pro_EA.mq5     (Main EA - growing each phase)
│
└── Include/
    └── ICT_Pro/
        ├── Common.mqh
        ├── Enums.mqh
        ├── Core/
        ├── Time/          (Phase 2+)
        ├── Risk/          (Phase 3+)
        ├── Filters/       (Phase 4+)
        ├── Structure/     (Phase 5+)
        ├── PriceDelivery/ (Phase 6+)
        ├── Trading/       (Phase 7+)
        └── Models/        (Phase 8+)
```

---

## ✅ FINAL SUCCESS CRITERIA

### **Must Pass All Tests**

**Test 1: Compilation**
- 0 errors
- 0-1 warnings
- Every phase

**Test 2: Data Gap (July 9-11, 2025)**
- Virtual SL closes at exact SL price
- NO runaway losses
- Log shows "🔴 VIRTUAL CLOSE"
- NO "Market closed" spam

**Test 3: Normal Trading**
- Takes valid trades
- Respects filters
- Follows model logic
- Manages positions correctly

**Test 4: Prop Firm Compliance**
- Daily limits enforced
- Cooldowns work
- Position limits work
- HUD shows status

**Test 5: Professional Quality**
- Clean code
- Proper error handling
- Good logging
- Clear HUD
- Stable operation

---

## 🎯 START COMMAND

```
"Build ICT Pro EA Phase 1: Foundation.

Create these files:
- Common.mqh (logging, utilities)
- Enums.mqh (ALL enums including EXIT_VIRTUAL_SLTP)
- BrokerAdapter.mqh (with tick advancement IsMarketOpen)
- HUD.mqh (basic status display)
- ICT_Pro_EA.mq5 (skeleton EA)

Must compile with 0 errors, 0 warnings.
IsMarketOpen() must detect data gaps using tick advancement check.
HUD must show market status.

Test: Load on chart, should show 'Market: OPEN' or 'CLOSED'.
Test: July 9-11, 2025 should detect data gap.

Deliver ZIP with full structure."
```

---

**This systematic approach builds a working EA incrementally, testing each phase thoroughly.**

**You'll have a WORKING TRADER by Phase 8, not Phase 11!**

🚀 **Good luck!**
