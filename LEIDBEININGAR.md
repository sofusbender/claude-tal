# Claude tal: uppsetning

## 1. Lyklar (gert einu sinni)
1. **Anthropic (Claude, nauðsynlegt):** console.anthropic.com → Billing: settu inn t.d. $5 → Settings › API Keys → Create Key → afritaðu (byrjar á `sk-ant-`).
2. **Microsoft Azure Speech (íslenskt tal og rödd, mælt með, frítt að ákveðnu marki):** portal.azure.com → stofnaðu aðgang (biður um kort en Free tier kostar ekkert) → Create resource → „Speech“ → Pricing tier **Free F0**, Region t.d. **North Europe** → Create → opnaðu resource-ið → **Keys and Endpoint** → afritaðu **Key 1** og **Location/Region** (t.d. `northeurope`).
3. **OpenAI (valfrjálst):** aðeins ef þú vilt ekki Microsoft. platform.openai.com › API keys.

Án Microsoft og OpenAI reynir appið innbyggt tal símans, en það skilur ekki alltaf íslensku og síminn hefur ekki alltaf íslenska rödd.

Ráð: settu mánaðarlegt hámark (spend limit) hjá Anthropic.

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
3. Opnaðu appið → settu Anthropic lykilinn og Microsoft lykil + svæði inn í ⚙︎ → Vista.
4. Haltu inni appelsínugula hnappnum, talaðu íslensku og slepptu. Stutt ýting = hlustar þar til þú ýtir aftur.
5. Fyrst spyr síminn um leyfi fyrir hljóðnema: veldu Leyfa.

## Hvað það getur og getur ekki
- Getur: talað fram og til baka á íslensku, svarað upphátt, leitað á netinu, munað hvert spjall, mörg spjöll (☰), byrjað nýtt (Nýtt), breytt persónuleika (⚙︎).
- Getur ekki: séð spjöllin þín eða verkefni (projects) á claude.ai, notað tengingar (Gmail o.fl.), eða þekkt röddina þína. Það hlustar aðeins meðan þú heldur hnappnum inni.
- Spjöll og lyklar eru geymd bara í þessum síma.
