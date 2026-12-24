# Rezultati ponovljenih eksperimenata (deo 7.7 notebooka `PINN_oscilator_inverzni.ipynb`)

Inverzni PINN za prigušeni oscilator m·u'' + μ·u' + k·u = 0 (m = 1, k = 400, tačno μ = 4),
40 šumnih merenja na fiksnim trenucima u [0, 1]. Svaka realizacija ima novu realizaciju šuma
i nove početne težine mreže. Podešavanja: tanh, 3 × 32 neurona, 30 kolokacionih tačaka,
λ = 10⁴, Adam sa stopom učenja 3·10⁻³, 30.000 koraka.

## Fajlovi

| fajl | sadržaj |
|---|---|
| `ponavljanja_sigma_0.01.csv` … `ponavljanja_sigma_0.20.csv` | 1.000 realizacija za σ = 0,01; 0,04; 0,1; 0,2 |
| `pocetne_tezine_sigma_0.04.csv` | isti podaci (σ = 0,04), 1.000 različitih početnih težina |
| `aktivacija_tanh.csv`, `aktivacija_sin.csv` | isti podaci (σ = 0,04), 100 početnih težina, tanh i sin |
| isti nazivi sa nastavkom `.npz` | sirovi nizovi (vidi dole) |

## Kolone `.csv` tabela (jedan red = jedna realizacija)

| kolona | značenje |
|---|---|
| `realizacija`, `sigma`, `seed` | redni broj realizacije, nivo šuma, seme početnih težina |
| `mu_pinn` | μ koje je naučio PINN |
| `mu_chi2`, `chi2_1sigma_donja`, `chi2_1sigma_gornja` | χ² procena (zna početne uslove) i njen 1σ interval |
| `mu_chi2_slobodni_pu` | χ² procena bez poznatih početnih uslova |
| `odstupanje_od_chi2`, `veliko_odstupanje` | `mu_pinn − mu_chi2` i da li je po apsolutnoj vrednosti veće od 0,5 |
| `rmse_prema_tacnom` | RMSE naučene krive prema tačnom rešenju, na 300 tačaka u [0, 1] |
| `rmse_na_podacima` | RMSE naučene krive prema šumnim merenjima, u 40 tačaka merenja |
| `gubitak_fizicki`, `gubitak_podaci`, `gubitak_ukupni` | delovi gubitka na kraju treninga (ukupni = fizički + λ · podaci) |
| `lambda`, `u0_pinn` | korišćeno λ i naučeno u(0) (tačno: 1) |

## Sadržaj `.npz` fajlova

```python
import numpy as np
z = np.load("ponavljanja_sigma_0.10.npz")
z["mu"], z["chi"], z["u_pred"].shape     # (1000,), (1000,), (1000, 300)
```

- iste veličine kao u tabeli: `mu`, `chi`, `chi_donja`, `chi_gornja`, `chi_slob`, `rmse_u`, `rmse_pod`,
  `fiz`, `pod`, `ukupno`, `lam`, `u0`
- `t_merenja` (40) i `U_merenja` (1000 × 40): merenja svake realizacije
- `t_test` (300), `u_tacno` (300) i `u_pred` (1000 × 300): tačno rešenje i naučene krive
- `koraci` i `istorija_mu` (broj zapisa × 1000): μ svake mreže na svakih 500 koraka treninga
- `sigma`, `seed`, `vreme_s`

Folder `_delovi/` sadrži međurezultate treninga i služi samo za nastavak prekinutog treninga.
