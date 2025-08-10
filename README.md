<div align="center">

<img src="public/chef-claude-icon.png" alt="Chef Claude Logo" width="96"/>

# Chef Claude

AI‑assisted recipe ideation: type (or paste) the ingredients you have, and Chef Claude suggests creative, step‑by‑step recipes.

</div>

## ✨ What It Does (Vision)
1. You enter a list of ingredients ("chicken thighs, lime, yogurt, cumin").  
2. Optionally set dietary or cuisine preferences (vegan, gluten‑free, Mediterranean, budget, quick, etc.).  
3. The app sends a structured prompt to an AI model (e.g. OpenAI / Anthropic / local LLM).  
4. Chef Claude returns 2–4 recipe ideas with: title, short description, ingredients (re‑balanced quantities), and clear step instructions.  
5. You can regenerate, refine ("spicier", "one‑pot"), or save a favorite.

Currently only the header scaffold exists; the remaining features are being built incrementally.

## 🧱 Tech Stack
- React 19 + Vite 7 (ESM, fast dev server)  
- Planned: Fetch / Streaming API for incremental AI responses  
- ESLint for linting  

## 📂 Current Project Structure
```
chef-claude/
	public/
		chef-claude-icon.png
	src/
		App.jsx         # Root component (will host layout + main form soon)
		Header.jsx      # Reusable header with logo + title
		App.css / index.css
```

Planned additions:
- `components/IngredientsForm.jsx`
- `components/RecipeResults.jsx`
- `lib/aiClient.js` (model call abstraction)
- `hooks/useRecipes.js`

## 🚀 Getting Started

### 1. Install dependencies
```
npm install
```

### 2. Start dev server
```
npm run dev
```
Open the printed local URL (usually `http://localhost:5173`).

### 3. (Upcoming) Add your AI key
Create a `.env` (NOT committed) once AI integration is added:
```
VITE_AI_PROVIDER=openai
VITE_OPENAI_API_KEY=sk-...
```
Or for Anthropic / others:
```
VITE_AI_PROVIDER=anthropic
VITE_ANTHROPIC_API_KEY=...
```
Values prefixed with `VITE_` are exposed to the client—never place secret server‑only keys here if/when you add a backend.

## 🧠 Prompt Design (Planned)
Example base prompt shape (pseudo‑JSON to be assembled in code):
```
SYSTEM: You are Chef Claude, an expert chef. Return concise, structured JSON only.
USER: {
	"ingredients": ["chicken thighs", "lime", "yogurt", "cumin"],
	"servings": 4,
	"cuisine": "any",
	"constraints": ["30 minutes", "one pan"],
	"style": "creative but practical"
}
ASSISTANT: { "recipes": [ ... ] }
```
We then parse JSON; if parsing fails we can attempt a repair pass.

## 🔐 Security & Privacy Notes
- Initial version is fully client‑side; API key exposure risk if calling model directly from browser.  
- Production recommendation: add a lightweight server (or edge function) that:  
	- Validates input length / content  
	- Attaches API key server‑side  
	- Optionally caches frequent ingredient sets  

## 🧪 Testing Strategy (Future)
- Unit: pure prompt builders & parsers.  
- Integration: mock AI client returning sample JSON.  
- Snapshot: recipe card rendering with varied data.  

## 🗺️ Roadmap
- [ ] Ingredients input form (textarea + chips)  
- [ ] Validation & ingredient normalization  
- [ ] AI client abstraction + provider switch  
- [ ] Loading / streaming UI (token stream -> incremental steps)  
- [ ] Multiple recipe cards + refine/regenerate actions  
- [ ] Save locally (localStorage)  
- [ ] Export / copy recipe  
- [ ] Accessibility polish (landmarks, focus states)  
- [ ] Optional authentication + cloud sync  

## 🤝 Contributing
1. Fork / branch: `feat/short-description`  
2. Keep PRs small & focused   

## 🧩 Design Principles
- Fast first result (< 2s to first token with streaming)  
- Clear structure: no wall of text—semantic grouping  
- Trustworthiness: explicit quantities & steps  
- Adaptability: swappable model/provider layer  

## 🐞 Troubleshooting
| Issue | Fix |
|-------|-----|
| Blank page | Ensure dev server is running & correct port opened |
| Image not showing | Path should be `/chef-claude-icon.png` in `public/` |
| Env vars ignored | Restart dev server after creating `.env` |

## 📜 License
Personal / educational use by default. 

---
Happy cooking with code! 🍳

