# The Momentum Academy - GATE ME PYQ Tests

Er. Shahbaz Nadeem ke GATE ME PYQ online tests: Engineering Mathematics, SOM, TOM, Thermodynamics, Production/Manufacturing aur Industrial Engineering.
Live timer, GATE calculator, GATE marking, Hinglish solutions, aur har test browser mein apne aap save hota hai.

Website: https://nadeemshahbaz150-beep.github.io/momentum-gate-tests/

## Daily Mixed Test

Roz raat 9 baje (IST) tak ek naya mixed test: 6 subjects se ~20 asli PYQs (60 min, GATE marking).

- Page: https://nadeemshahbaz150-beep.github.io/momentum-gate-tests/daily.html (aaj ka test), `daily.html?d=YYYY-MM-DD` (purana din)
- Data: `daily/YYYY-MM-DD.js` (us din ke sawaal, solutions, figures), `daily/index.js` / `daily/index.json` (saare dino ki list)
- Browser history: localStorage `momentum-gate-daily-v1:<date>:history` (har din alag)
- Generator (box par): `python3 /workspace/gate-site/daily_gen.py --push` — subject banks `src/*.tsx` se sawaal chunta hai,
  used ids `/home/box/gate_daily_site/used_questions.json` mein rakhta hai (subject ka pool khatam hone tak repeat nahi).
  Options: `--date YYYY-MM-DD`, `--dry-run`, `--force`, `--n 20`, `--minutes 60`.
