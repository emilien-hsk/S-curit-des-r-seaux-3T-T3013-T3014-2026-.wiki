# TP1 — OSINT : l'empreinte d'une entreprise (ACME-BE)

> 4h · Reconnaissance (MITRE ATT&CK TA0043) · Cible : ACME-BE (fictive, local) + ephec.be (lecture seule, OSINT passif uniquement)

## 📋 Sommaire
- [Règles du jeu](#règles-du-jeu)
- [Mission 0 — Lancer ACME](#mission-0--lancer-acme)
- [Mission 1 — La vitrine](#mission-1--la-vitrine)
- [Mission 2 — Les fichiers parlent](#mission-2--les-fichiers-parlent)
- [Mission 3 — Les fichiers qui mentent](#mission-3--les-fichiers-qui-mentent)
- [Mission 4 — Sources publiques en ligne](#mission-4--sources-publiques-en-ligne)
- [Mission 5 — Le kit du fraudeur](#mission-5--le-kit-du-fraudeur)
- [Mission 6 — Phishing kit (SET)](#mission-6--phishing-kit-set)
- [Mission 7 — Se défendre](#mission-7--se-défendre)
- [Flags](#-flags)
- [Boîte à outils](#-boîte-à-outils)
- [À retenir pour l'examen](#-à-retenir-pour-lexamen)

---

## Règles du jeu
- **Cibles autorisées** : `ACME-BE` en local (`http://localhost:8080`) + `ephec.be` en lecture seule (OSINT passif only — pas de scan, pas de connexion, pas de test d'identifiants).
- **Mission 6** : clonage uniquement en local, identifiants bidons, jamais de vrai lien envoyé.
- **RGPD** : énumération de personnes = uniquement sur ACME (fictif). Jamais sur une personne réelle de l'EPHEC.
- **IA** : tuteur oui, presse-bouton non → je dois pouvoir tout expliquer à l'oral.

---

## Mission 0 — Lancer ACME
- [ ] `git clone https://github.com/xavierdubruille/secu_tp.git`
- [ ] `cd secu_tp/TP1-osint/cible && docker compose up -d && docker ps`
- [ ] `http://localhost:8080` accessible
- [ ] `tp1/fiche.md` créé, commit + push

---

## Mission 1 — La vitrine
*(flags 1, 2)*

| Info | Source | Fuite volontaire ? |
|---|---|---|
| Personnes & rôles | Jean Lefevre CEO Sophie Maes - Responsable IT | |
| Format des e-mails |  s.maes@acme-be.example| |
| Visible sans être destiné à l'être |Non | |

**Question** : volontaire vs fuite — pourquoi la différence compte ?
> 

---

## Mission 2 — Les fichiers parlent
*(flags 3, 4, 5, 9)*

| Élément | Trouvaille | Source |
|---|---|---|
| Siège d'ACME (adresse) | | |
| Auteur / outil / date des documents | | |
| Personne invisible sur le site | | |

**Questions**
- Pourquoi une photo de téléphone embarque une position ?
  > 
- Que peut faire un fraudeur d'un nom de compte Windows ?
  > 

---

## Mission 3 — Les fichiers qui mentent
*(flags 6, 7, 8)*

| Fichier | Ce qu'il cache | Méthode utilisée |
|---|---|---|
| | | |
| | | |
| | | |

**Questions**
- Encoder vs chiffrer :
  > 
- Pourquoi ne jamais se fier à l'extension d'un fichier ?
  > 

---

## Mission 4 — Sources publiques en ligne
*(ephec.be — lecture seule)*

```bash
whois ephec.be
dig ephec.be MX +short
dig ephec.be TXT +short
```

- **MX / TXT** → infrastructure mail devinée :
  > 
- **crt.sh** (sous-domaines) :
  > 
- **Wayback Machine** (ce qui a changé) :
  > 
- **Google dorks testés** :
  Dork le plus rentable pour un fraudeur :
  > 

---

## Mission 5 — Le kit du fraudeur

| Question du fraudeur | Réponse | Source |
|---|---|---|
| Qui convaincre de faire un virement ? | | |
| Au nom de qui écrire ? | | |
| Adresse e-mail à imiter (déduite) | | |
| Quand frapper ? | | |
| Détails internes crédibles (≥2) | | |
| Portail de connexion utilisé | | |

**Maillon le plus facile à casser pour ACME** :
> 

---

## Mission 6 — Phishing kit (SET)
*(flag 10 — labo isolé uniquement)*

1. `setoolkit` → Social-Engineering Attacks → Website Attack Vectors → Credential Harvester → Site Cloner
2. Cible clonée : `http://localhost:8080/webmail.html`
3. Test : `test` / `test123`

**Observations**
- Détail qui trahissait la fausse page :
  > 
- Pourquoi le MFA réduit l'intérêt de l'attaque :
  > 
- Pourquoi un gestionnaire de mots de passe protège quasi automatiquement :
  > 

---

## Mission 7 — Se défendre
- [ ] `mat2` sur `siege.jpg` + comparaison `exiftool` avant/après
- [ ] 3 recommandations pour ACME (une par type de fuite, dont une anti-phishing)
- [ ] 1 action personnelle (pseudo / photos / comptes oubliés / MFA)

| Recommandation | Fuite visée |
|---|---|
| 1. | |
| 2. | |
| 3. (anti-phishing) | |

**Action pour moi** :
> 

---

## 🚩 Flags

| # | Flag | Mission | Où trouvé | Commande / méthode |
|---|---|---|---|---|
| 1 |ACME{robots_cache_le_backup} | 1 | | |
| 2 |ACME{html_source_oublie} | 1 | | |
| 3 |ACME{qr_code_scanne}| 2 | | |
| 4 | ACME{zoom_sur_le_postit} | 2 | | |
| 5 | | 2 | | |
| 6 | | 3 | | |
| 7 | | 3 | | |
| 8 | | 3 | | |
| 9 | | 2 | | |
| 10 | | 6 | | |

---

## 🧰 Boîte à outils

| Outil | Usage | Local / En ligne |
|---|---|---|
| `exiftool` | Métadonnées (auteur, logiciel, dates, GPS) | Local |
| `file`, `strings`, `binwalk` | Vrai type, chaînes, fichiers imbriqués | Local |
| `base64`, `zbarimg` | Décodage base64, QR code | Local |
| `mat2` | Nettoyage de métadonnées (défense) | Local |
| `whois`, `dig` | Domaine, DNS (MX/TXT) | En ligne |
| Google dorks | `site:`, `filetype:`, `inurl:`, `intitle:` | En ligne |
| `crt.sh` | Sous-domaines via Certificate Transparency | En ligne |
| Wayback Machine | Anciennes versions d'un site | En ligne |
| `sherlock` | Pseudo sur des centaines de sites | En ligne |
| Have I Been Pwned | Fuites liées à un e-mail | En ligne |
| `setoolkit` (SET) | Clonage de portail (labo isolé) | VM isolée |

---

## 🎓 À retenir pour l'examen
1. Reconnaissance **passive** vs **active**
2. Métadonnées : ce qu'un fichier révèle sans qu'on le voie + comment nettoyer
3. Encoder ≠ chiffrer ; l'extension ne prouve pas le type
4. Ce que révèlent les sources publiques (DNS, crt.sh, Wayback) sans toucher la cible
5. Kit du fraudeur → phishing kit → fraude au CEO ; pourquoi MFA + vérif URL + double validation
6. Pour chaque fuite, une parade ; limite RGPD (pas de personne réelle)