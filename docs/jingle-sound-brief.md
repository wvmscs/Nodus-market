# Brief sonorisé — Jingle « Constellatio Nodorum »

Durée : 20 s — Tempo : 100 BPM — Signature : 4/4 (1 mesure = 2,4 s, soit ~8 mesures sur 20 s, dernière mesure en fondu).

## Structure harmonique

Tonalité : **La mineur** (relatif majeur : Do majeur). Ambiance sombre, ouverte,Electronic.

| Phase | Temps | Mesures | Accord / Nappe | Fonction |
|-------|-------|---------|----------------|----------|
| Éveil | 0–2 s | M1 (partielle) | La m (La–Do–Mi), nappe synthé montante | Installation |
| Connexion | 2–6 s | M1–M2 | La m → Mi m (Mi–Sol–Si) | Rythme qui s'installe |
| Constellation | 6–12 s | M3–M5 | La m → Fa (Fa–La–Do) → Do (Do–Mi–Sol) → Sol7 (Sol–Si–Ré–Fa) | Mélodie principale, progression i–VI–III–VII |
| Réseau | 12–16 s | M6–M7 | Retour La m, ajout de 9e (Si) en nappe, montée vers le titre | Impact |
| Titre | 16–19 s | M7–M8 (partielle) | La m résolu, arpège descendant La–Mi–Do–La | Résolution |
| Fermeture | 19–20 s | M8 (fondu) | La m, note tenue de Mi (5e) qui s'éteint en fondu | Outro |

## Sound design par phase

### 1. Éveil (0–2 s)
- **Bip doux** : sinusoïde pure, 880 Hz (La5), attaque 10 ms, relâchement 300 ms. Volume faible (-18 dB).
- **Montée de synthé** : nappe à oscillateurs sawtooth filtrés (passe-bas montant de 200 Hz à 2 kHz), accord La m. Attack 1,5 s.

### 2. Connexion (2–6 s)
- **Kick discret** : sine à 60 Hz avec pitch drop, sur les temps 1 et 3 de chaque mesure. Volume -12 dB.
- **Hi-hat** : noise filtré passe-haut, croches, volume -20 dB, panoramique alterné.
- **Bips de connexion** : à chaque nouvel nœud, bip court à 1320 Hz (Mi6), 50 ms, volume -15 dB.

### 3. Constellation (6–12 s)
- **Mélodie principale** : lead synthé (carré + légère distorsion), jouant La4–Do5–Mi5–Ré5 sur M3–M4, puis La4–Fa4–La4–Sol4 sur M5. Vibrato léger (5 Hz, 20 cents).
- **Nappe** : pads La m → Fa → Do, release long (1 s).
- **Riser** : noise blanc montant en fréquence sur la dernière mesure (M5), pour préparer le zoom.

### 4. Réseau (12–16 s)
- **Impact sonore** (à 16 s, image 376) : sub-bass hit (sine 50 Hz, 400 ms) + crash cymbale inversée (reverse crash, 1 s) + flash de bruit blanc.
- **Arpège montant** : 16e notes en La m9 sur M6–M7, synthé pluck, panoramique large.
- **Paquets lumineux** (si variante « data ») : bips courts à hauteur variable (gamme pentatonique La mineur) synchronisés sur les nœuds.

### 5. Titre (16–19 s)
- **Mélodie qui se résout** : lead descend La5–Mi5–Do5–La4, avec relâchement long. Réverbération généreuse (2,5 s, 30 % wet).
- **Kick** : uniquement sur le temps 1, plus discret.

### 6. Fermeture (19–20 s)
- **Note tenue** : Mi5 (sinusoïde + harmonique douce), fondu de sortie 1 s.
- **Dernier point lumineux** : bip final à 660 Hz (Mi5), 100 ms, qui s'éteint avec la note.

## Mix global

- Master : limiter doux (-1 dBTP), légère compression (ratio 3:1, attaque 10 ms, relâchement 100 ms).
- Panoramique : kick et basse au centre, mélodie légèrement à droite (+10 %), nappe large (stéréo 100 %).
- Automations : filtre passe-bas global qui s'ouvre sur M3–M6 (constellation) puis se referme progressivement jusqu'à la fin.
