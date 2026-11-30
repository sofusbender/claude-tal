# Claude tal: uppsetning

## 1. Lyklar (gert einu sinni, í tölvu er þægilegast)
1. **Anthropic (Claude):** console.anthropic.com → skráðu þig inn → Billing: settu inn t.d. $5 → Settings › API Keys → Create Key → afritaðu (byrjar á `sk-ant-`).
2. **OpenAI (eyru og rödd):** platform.openai.com → skráðu þig inn → Billing: settu inn t.d. $5 → API keys → Create new secret key → afritaðu (byrjar á `sk-`).
3. (Valfrjálst, betri íslensk rödd) **Microsoft Azure Speech:** portal.azure.com → Create resource → „Speech“ → veldu Free tier (F0) og svæði t.d. North Europe → Keys and Endpoint → afritaðu Key 1 og svæðið (t.d. `northeurope`).

Ráð: settu mánaðarlegt hámark (spend limit) á báðum stöðum. Venjulegt spjall kostar örfáar krónur.

## 2. Setja appið á netið
Appið er bara þessi mappa (index.html, manifest.json og myndir). Það þarf að vera á https slóð svo síminn leyfi hljóðnemann.

**Leið A, Netlify Drop (engin forritun):**
1. Í tölvu: opnaðu app.netlify.com/drop og búðu til frían aðgang.
2. Dragðu alla `claude-tal` möppuna inn á síðuna.
3. Þú færð slóð eins og `https://eitthvad.netlify.app`. Opnaðu hana í símanum.

**Leið B, GitHub Pages:** búðu til tóma geymslu (repo) á GitHub og láttu Claude vita. Claude setur skrárnar inn og kveikir á Pages.

## 3. Í símanum
1. Opnaðu slóðina í **Safari** (iPhone) eða **Chrome** (Android).
2. Deila-hnappurinn → **Add to Home Screen** („Bæta á heimaskjá“). Nú er „Claude tal“ app á heimaskjánum.
3. Opnaðu appið → settu lyklana inn í ⚙︎ → Vista.
4. Haltu inni appelsínugula hnappnum, talaðu íslensku og slepptu. Stutt ýting = hlustar þar til þú ýtir aftur.
5. Fyrst spyr síminn um leyfi fyrir hljóðnema: veldu Leyfa.

## Hvað það getur og getur ekki
- Getur: talað fram og til baka á íslensku, svarað upphátt, leitað á netinu, munað hvert spjall, mörg spjöll (☰), byrjað nýtt (Nýtt), breytt persónuleika (⚙︎).
- Getur ekki: séð spjöllin þín eða verkefni (projects) á claude.ai, notað tengingar (Gmail o.fl.), eða þekkt röddina þína. Það hlustar aðeins meðan þú heldur hnappnum inni.
- Spjöll og lyklar eru geymd bara í þessum síma.
