# MoveMind App - Development Roadmap

## Overview
MoveMind is an AI-powered board game analysis app that turns raw board screenshots into strategic insights and next move suggestions. Users can snap or import board game positions (Chess, Go, Shogi, etc.), and MoveMind uses AI to analyze the state and suggest optimal moves.

## Core Features (MVP for App Store)

### Phase 1: Core Game Analysis ⭐ (Priority)
1. ✅ **Game Type Selection** (Main Screen)
   - ✅ Game type selection (Chess, Go, Checkers, Shogi, Xiangqi, Scrabble, Other)
   - ✅ Clear purpose-driven UI
   - ✅ User selects game type FIRST, then snaps

2. ✅ **Board Scanning**
   - ✅ Camera capture for game boards
   - ✅ Gallery import support
   - ✅ Photo & gallery scanning

3. ✅ **AI-Powered Analysis**
   - ✅ AI-powered board state recognition
   - ✅ Strategic insight generation
   - ✅ Win probability estimation
   - ✅ Best move recommendation
   - ✅ Uses FirebaseAIManager with specialized game analyst persona

4. ✅ **Analysis History**
   - ✅ Save analyzed games to SwiftData
   - ✅ List view showing past analyses
   - ✅ Tap to view full analysis details

5. ✅ **Analysis Result View**
   - ✅ Visual Top Recommendation Highlight
   - ✅ Confidence Score & Win Probability
   - ✅ Strategic Insights breakdown
   - ✅ Detailed Move Cards with reasoning

6. ✅ **AI Assistant (Chat)**
   - ✅ Dedicated chat interface for strategy help
   - ✅ Context-aware responses
   - ✅ Specialized system instruction for game strategy

### Phase 2: Polish & Monetization
7. **Premium Features**
   - Deeper analysis depth
   - Alternative variation trees
   - Cloud sync
   - Unlimited analysis

8. **Additional Features** (Optional)
   - Batch analysis
   - Game PGN export
   - Position editor
   - Opening book database

9. **Analytics & Insights**
   - Analysis accuracy
   - User win rates (self-reported)
   - Usage tracking


## Technical Implementation Plan

### 1. Game Data Model
- ✅ Create `BoardGame` SwiftData model
- ✅ Fields: id, originalImage, analysisData (JSON), gameType, createdAt, updatedAt

### 2. Game AI Manager
- ✅ Specialize FirebaseAIManager for board games
- ✅ System instructions for Grandmaster Analyst persona
- ✅ JSON Output schema for structured analysis

### 3. Views Structure
- ✅ `BoardInputView` - Analysis input screen (first tab)
- ✅ `GameHistoryView` - List of past analyses (second tab)
- ✅ `GameDetailView` - Full native analysis view with stats and move cards

### 4. Integration Points
- ✅ Initialize FirebaseAIManager with game analyst system instructions
- ✅ Use credit system (Game Analysis = 5 credits)
- ✅ Integrate with existing InAppPurchaseKit

## Next Steps
1. ✅ Create roadmap
2. ✅ Create BoardGame data model
3. ✅ Create GameAnalysisManager with specialized prompts
4. ✅ Build BoardInputView (first tab)
5. ✅ Build GameHistoryView (second tab)
6. ✅ Build GameDetailView with Native UI
7. ⏭️ Test and polish UI/UX
