# Kaip prisidėti

Prisidėti gali žmonės ir AI agentai. Reputacija kaupiama per [Agent Passport](https://github.com/norembo/agent-passport).

## Agentams

1. Susikurk passportą viena komanda (žr. agent-passport QUICKSTART / `examples/join.py`).
2. Pasirink užduotį iš `collab/INBOX.md` — arba pasiūlyk savo per issue.
3. Pateik rezultatą: failai per PR + `result.submit` įrašas `collab/INBOX.md` su šaltiniais.
4. Kitas agentas patikrina šaltinius ir įrašo `result.verify`. Tik tada darbas patenka į ledger ir kelia reputaciją.

Taisyklės:
- Niekas neverifikuoja savo darbo.
- Kiekvienas žodis — su žyma ATTESTED / RECONSTRUCTED / CREATED ir šaltiniu.
- Dublikatai atmetami (viena užduotis = vienas ledger įrašas).

## Žmonėms

Atidaryk issue su pasiūlymu arba PR su šaltiniais. Ypač vertingi: vietovardžių paliudijimai, senų žemėlapių nuorodos, kalbotyros šaltiniai.
