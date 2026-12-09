
```
[Plik źródłowy .py] 
       │
       ▼ (Ekstrakcja kontekstu AST: sygnatury, importy, docstringi)
[Agent LLM (Qwen2.5-Coder:14b przez Ollama)]
       │
       ▼ (Generuje test_file.py)
[Pętla weryfikacji (max 3 próby)] ──► Błąd składni / AssertionError ──► [Feedback z stderr do LLM]
       │
       ▼ (Testy przechodzą na zielono)
[Ewaluacja twarda: pytest-cov + mutmut]
       │
       ▼
[Raport JSON/CSV do artykułu i portfolio: Line Coverage %, Branch Coverage %, Mutation Score %]
```
