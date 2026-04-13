# OS v2.0 — Poker Operating System
## Streamlit App — v2.06

### Novedades v2.06
- ✅ **Claude API** reemplaza Gemini + Groq — M4 Coach y SunChat funcionan con una sola key
- ✅ **Drill IA** — nuevo módulo conversacional: spots reales + feedback Claude en tiempo real
- ✅ **Tab 9 Análisis v2.10** — 5 sub-tabs nuevos:
  - ⚡ Briefing pre-sesión (10s antes de jugar)
  - 🎯 EV desglosado por acción (fold/call/raise)
  - 💪 Análisis de fortalezas + auditoría fortalezas falsas
  - 📐 Drill transfer analysis (¿se está transfiriendo a mesa?)
  - 🔧 GTO Wizard button + auditoría del sistema
- ✅ **DRILL_ENGINE** — instrucción concreta para cualquier spot (fallback inteligente)
- ✅ **Bug fix** — `capture_and_calculate_post_session_friction` ahora disponible
- ✅ **16 funciones nuevas** migradas desde v2.10 del notebook

### Despliegue en Streamlit Cloud (recomendado)

1. Crea una cuenta gratuita en [streamlit.io](https://streamlit.io)
2. Crea un repositorio en GitHub (puede ser privado)
3. Sube estos 3 archivos:
   - `app.py`
   - `os_library.py`
   - `requirements.txt`
4. En Streamlit Cloud: "New app" → selecciona tu repo → `app.py`
5. Deploy. En ~2 minutos tienes tu URL fija.

### Uso local (alternativa)

```bash
pip install streamlit pandas numpy plotly scipy
streamlit run app.py
```

### Configuración IA Coach

En la barra lateral → expander "🤖 IA Coach (Claude)":
- Introduce tu `ANTHROPIC_API_KEY` (console.anthropic.com)
- Activa M4 Coach, SunChat y/o Drill IA

### Flujo de sesión recomendado

1. **ANTES de jugar:** Tab "🔬 Análisis v2.10" → sub-tab "⚡ Briefing" → lee el drill activo (10 segundos)
2. **Juega** con el drill en mente
3. **Post-sesión:** Sube tu .txt exportado de PokerStars
4. Ajusta sliders R/A/V de fricción en la barra lateral
5. Pulsa **▶ Ejecutar análisis**
6. Revisa tabs: Drill → Leaks → SunChat/Drill IA para entrenamiento

### Qué incluye

- ✅ Parser HH real v1.99
- ✅ Métricas core (BB/100, EV/h, sesión actual)
- ✅ ROI ranking + familias de leaks
- ✅ DRILL_ENGINE — 4 spots con instrucción por nivel
- ✅ M4 Coach + SunChat conversacional (Claude API)
- ✅ Drill IA — entrenamiento con spots reales y feedback inmediato
- ✅ EV por acción (fold/call/raise) — qué acción concreta pierde más
- ✅ EV por calle y posición
- ✅ Briefing pre-sesión en 10 segundos
- ✅ Análisis fortalezas + fortalezas falsas
- ✅ Drill transfer analysis
- ✅ GTO Wizard button (copy-paste listo)
- ✅ M5 Pool fingerprint
- ✅ Comparativa hero vs referencia NL2 por posición
- ✅ Gráfico sesiones + tabla detalle
- ✅ Red line / Blue line
- ✅ KPIs con semáforos
- ✅ Detección tilt
- ✅ Progreso hacia M2
