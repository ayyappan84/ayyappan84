# 🎯 QUICK START FOR NEW AI PLATFORM

## **What You're Building**
Complete ICT Trading EA for prop firms with 10 systematic phases.

## **Critical Files**
1. **SYSTEMATIC_BUILD_PLAN.md** - Complete build guide (READ THIS FIRST!)
2. **PHASE_STRUCTURE.txt** - Exact folder structure for each phase
3. **LESSONS_LEARNED.md** - All errors encountered and how to avoid them

## **Key Differences from Standard Build**
✅ **Main EA from Phase 1** (not Phase 11)  
✅ **HUD from Phase 1** (grows with each phase)  
✅ **Filters BEFORE Models** (Phase 4 vs Phase 10)  
✅ **Working Trader by Phase 8** (not Phase 11)  
✅ **Each phase = ZIP deliverable**  

## **Non-Negotiable Requirements**

### **1. Virtual SL/TP Protection (Phase 7)**
```cpp
void CheckVirtualSLTP() {
   // For each position:
   // If price >= SL (sell) or price <= SL (buy) → FORCE CLOSE
   // If price <= TP (sell) or price >= TP (buy) → FORCE CLOSE
}
```
**Why:** MT5 tester can't execute SL/TP during data gaps.  
**Test:** July 9-11, 2025 - Must close at SL, not run away.

### **2. IsMarketOpen() Tick Advancement (Phase 1)**
```cpp
static datetime lastTickTime = 0;
if(tick.time == lastTickTime) {
   unchangedCount++;
   if(unchangedCount >= 3) return false;  // Data gap!
}
lastTickTime = tick.time;
```
**Why:** Can't compare two frozen timestamps.  
**Test:** Should detect data gaps and block trades.

### **3. Every Phase Must Compile Cleanly**
- 0 errors
- 0-1 warnings (acceptable)
- Working EA at each step

### **4. ZIP Deliverable Every Phase**
```
ICT_Pro_EA_PhaseX.zip
├── README.txt
├── TESTING.txt
├── CHANGELOG.txt (Phase 2+)
├── Experts/ICT_Pro_EA.mq5
└── Include/ICT_Pro/...
```

## **Phase Sequence (10 Phases)**

**Phase 1:** Foundation (BrokerAdapter, HUD, skeleton EA)  
**Phase 2:** Time System (sessions, NY time)  
**Phase 3:** Risk & Safety (position sizing, prop limits)  
**Phase 4:** Filters (spread, volatility - BEFORE models!)  
**Phase 5:** Market Structure (BOS, CHoCH, bias)  
**Phase 6:** Liquidity & PD (FVG, OB, liquidity pools)  
**Phase 7:** Trade Management (VIRTUAL SL/TP!, breakeven, trailing)  
**Phase 8:** First Working Trader (ICT2022 model only) ← **WORKING EA!**  
**Phase 9:** Exit Engine (smart exits, opposite MSS)  
**Phase 10:** Additional Models (other 7 models - optional)  

## **HUD Evolution**

**Phase 1:** Status only  
**Phase 2:** + Session, Time  
**Phase 3:** + Risk, Limits  
**Phase 4:** + Filter status  
**Phase 5:** + Bias, Structure  
**Phase 6:** + PD zones, FVGs  
**Phase 7:** + Position info  
**Phase 8:** + Model status  

## **Testing Requirements**

### **Every Phase:**
- Compile: 0 errors
- Load on chart: Initializes
- HUD displays: Shows correct info

### **Phase 7 (CRITICAL):**
```
Test: July 9-11, 2025 EURUSD
- Open manual position July 9
- Set SL at 1.17299
- Data gap July 10
- Virtual SL MUST close at 1.17299
- Loss MUST be ~$150 (NOT $1,956!)
- Log MUST show: "🔴 VIRTUAL CLOSE"
```

### **Phase 8:**
```
Test: July 1-31, 2025 EURUSD
- Should take ICT2022 trades
- All trades have SL/TP
- Filters block bad conditions
- Prop limits enforced
- Virtual protection works
```

## **Common Errors to Avoid**

**Error 1:** Function signature mismatch  
→ Always match exact parameter count

**Error 2:** Missing enum values  
→ Define ALL enums in Phase 1

**Error 3:** Unchecked OrderSend  
→ Always: `bool sent = OrderSend()`

**Error 4:** NULL pointer use  
→ Always check: `if(ptr != NULL)`

**Error 5:** Static variable confusion  
→ Document when using `static`

## **Start Command**

```
"Build ICT Pro EA Phase 1: Foundation.

Create:
- Common.mqh (logging, utilities)
- Enums.mqh (ALL enums including EXIT_VIRTUAL_SLTP)
- BrokerAdapter.mqh (tick advancement IsMarketOpen)
- HUD.mqh (basic status)
- ICT_Pro_EA.mq5 (skeleton)

Requirements:
- 0 errors, 0 warnings
- IsMarketOpen() detects data gaps
- HUD shows market status
- ZIP deliverable with full structure

Test: Load on chart, verify HUD shows 'Market: OPEN/CLOSED'.
Test: July 9-11, 2025 should detect gap."
```

## **Timeline**

**Week 1:** Phases 1-4 (Foundation, Time, Risk, Filters)  
**Week 2:** Phases 5-6 (Structure, PD Arrays)  
**Week 3:** Phases 7-8 (Trade Management, First Trader)  
**Week 4:** Phases 9-10 (Exit Engine, Additional Models)  

**Total:** 3-4 weeks for complete production EA

## **Success Criteria**

✅ Each phase compiles cleanly  
✅ Each phase has working EA  
✅ HUD evolves with features  
✅ Filters work before models  
✅ Virtual SL/TP protects (Phase 7)  
✅ Working trader by Phase 8  
✅ Data gap test passes  
✅ Prop firm limits enforced  
✅ Professional code quality  

## **Final Deliverable Structure**

```
ICT_Pro_EA_PRODUCTION.zip (Phase 10)
├── Documentation/
│   ├── INSTALLATION.txt
│   ├── USER_MANUAL.txt
│   ├── TECHNICAL_REFERENCE.txt
│   └── TROUBLESHOOTING.txt
├── Experts/
│   └── ICT_Pro_EA.mq5
└── Include/ICT_Pro/
    ├── Core/ (2 files)
    ├── Time/ (3 files)
    ├── Risk/ (2 files)
    ├── Filters/ (3 files)
    ├── Structure/ (3 files)
    ├── PriceDelivery/ (5 files)
    ├── Trading/ (5 files)
    └── Models/ (9 files)

Total: ~35 files
```

---

## 🚀 **Ready to Start!**

**Platform:** Cursor AI, Windsurf, or Copilot  
**Approach:** Systematic, phase-by-phase  
**Quality:** Test each phase thoroughly  
**Speed:** 3-4 weeks (don't rush!)  

**Load SYSTEMATIC_BUILD_PLAN.md and begin with Phase 1!**

---

**Good luck! 🎯**
