# Laboratoire 3 – Électronique de Puissance II (Elpui2)
## Dimensionnement, Régulation en Cascade et Validation HIL d'un Convertisseur Dual Active Bridge (DAB)

Ce dépôt contient les modèles de simulation (**PLECS**), les scripts d'initialisation (**MATLAB**), les relevés expérimentaux (**.csv**) ainsi que le rapport complet et les analyses graphiques (**Jupyter Notebook**) réalisés dans le cadre du **Laboratoire 3 d'Électronique de Puissance II** (HEIG-VD).

>  **Rapport principal à consulter :** [`Labo3_Elpui2.ipynb`](./Labo3_Elpui2.ipynb)


##  Objectifs du laboratoire

1. **Dimensionnement analytique** des éléments passifs (\(L_\sigma\), \(C_{dc}\)) et synthèse des régulateurs PI en cascade (boucle interne de courant et boucle externe de tension) par le **critère symétrique**.
2. **Simulation idéale (Étape 1) :** Validation de la régulation de courant seule avec sources de tension idéales en entrée et en sortie (\(U_1 = U_2 = 150\text{ V}\)).
3. **Simulation en cascade (Étape 2) :** Régulation dynamique de la tension du bus continu secondaire face à des sauts de charge nominaux (\(1\text{ kW}\)) et des échelons de consigne (\(150\text{ V} \to 160\text{ V}\)).
4. **Validation Hardware-in-the-Loop – HIL (Étape 3) :** Déploiement en temps réel de la partie puissance sur **PLECS RT-Box** et de la loi de commande sur microcontrôleur **TI C2000 (ControlCARD)**, suivi de la comparaison des performances offline et temps réel.


## Paramètres et Dimensionnement retenus

| Paramètre | Symbole | Valeur | Unité |
| :--- | :---: | :---: | :---: |
| **Puissance nominale** | \(P_{nom}\) | `1000` | \(\text{W}\) |
| **Tensions nominales (Entrée / Sortie)** | \(U_1\), \(U_2\) | `150` | \(\text{V}\) |
| **Fréquence de découpage** | \(f_{sw}\) | `10` | \(\text{kHz}\) |
| **Déphasage nominal** | \(\varphi_{nom}\) | `25` | \(^\circ\) |
| **Inductance de transfert** | \(L_\sigma\) | `134.55` | \(\mu\text{H}\) |
| **Condensateur de sortie** | \(C_{dc}\) | `160.5` | \(\mu\text{F}\) |
| **PI Courant (Simulation / MCU rad)** | \(K_{p,I}\) / \(K_{i,I}\) | `0.00897` / `22.43` (`0.0564` / `140.9`) | \(\text{p.u./A}\) (\(\text{rad/A}\)) |
| **PI Tension** | \(K_{p,V}\) / \(K_{i,V}\) | `0.0561` / `6.53` | \(\text{A/V}\) / \(\text{A/(V}\cdot\text{s)}\) |


## Structure du dépôt

```text
├── Labo3_Elpui2.ipynb        # 📘 Notebook principal : calculs, graphiques et analyse complète du rapport
├── plecs/                    # Modèles PLECS (Simulation idéale, cascade et modèle HIL RT-Box + C2000)
├── matlab/                   # Scripts d'initialisation des paramètres système et régulateurs
├── data/                     # Exportations CSV des oscilloscopes PLECS et relevés HIL temps réel
└── README.md                 # Documentation du dépôt
```



##  Exécution du Notebook

Pour reproduire les calculs et afficher l'ensemble des graphiques du rapport localement :

1. Clonez le dépôt :
   ```bash
   git clone <URL_DU_DEPOT>
   cd <NOM_DU_DEPOT>
   ```
2. Installez les dépendances Python requises :
   ```bash
   pip install pandas matplotlib jupyter
   ```
3. Ouvrez le rapport interactif :
   ```bash
   jupyter notebook Labo3_Elpui2.ipynb
   ```
