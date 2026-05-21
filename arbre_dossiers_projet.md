# 🗂️ Arbre du projet — projet_zeta

> Généré le 21 mai 2026 à 11:50  
> Profondeur : L7 | Exclusions : `zeta_env`

```
/home/riemann/projet_zeta
├── config
│   ├── zeros_config1.yaml
│   └── zeros_config.yaml
├── csv
│   ├── T1000_V1
│   │   ├── zeros_intermediaire.csv
│   │   └── zeros_zeta_final.csv
│   ├── T1000_V2
│   │   ├── zeros_zeta_T10000_20260424_205325.csv
│   │   └── zeros_zeta_T10000_intermediaire_20260424_205325.csv
│   └── T10Demo
│       └── resultats_zeta.csv
├── docs
│   ├── archive
│   │   └── zeros_partiels_206.csv
│   ├── csv
│   │   ├── T1000_V1
│   │   │   ├── resultats_zeta.csv
│   │   │   └── zeros_intermediaire.csv
│   │   └── T1000_V2
│   │       ├── zeros_T10000_10142.csv
│   │       └── zeros_zeta_T10000_20260424_205325.csv
│   ├── images
│   │   ├── T1000_V2
│   │   │   ├── zeros_zeta_T10000_20260424_205325.png
│   │   │   ├── zeros_zeta_T10000_etape1_Exc.png
│   │   │   └── zeros_zeta_T10000_Exc_20260424_205325.png
│   │   └── T10Demo
│   │       └── zeta_demovisualisation.html
│   ├── logs
│   │   ├── T1000_V1
│   │   │   └── zeros_zeta.log
│   │   └── T1000_V2
│   │       └── zeros_zeta_T10000_20260424_205325.log
│   ├── animation_theta.html
│   └── index.html
├── images
│   ├── T1000_V1
│   │   └── zeros_zeta_T10000_etape1_Exc_bug-overflow.png
│   ├── T1000_V2
│   │   ├── zeros_zeta_T10000_20260424_205325.png
│   │   ├── zeros_zeta_T10000_etape1_Exc.png
│   │   └── zeros_zeta_T10000_Exc_20260424_205325.png
│   └── T10Demo
│       ├── zeta_demoExc.png
│       ├── zeta_demoia1.png
│       ├── zeta_demoia2.png
│       ├── zeta_demomatplotRel.png
│       ├── zeta_demoplotlyImg.png
│       └── zeta_demoresultatsCal.png
├── lean_projects
├── logs
│   ├── hwd
│   │   └── gpu
│   │       └── gpu_info.csv
│   ├── T1000_V1
│   │   └── zeros_zeta.log
│   ├── T1000_V2
│   │   └── zeros_zeta_T10000_20260424_205325.log
│   └── T10Demo
├── notebooks
├── nvtop
├── pdf
│   └── optimisation
│       └── analyse_problemes_v2_v3_phase0_20260511-5.pdf
├── requirements
│   ├── requirements_workspace.txt
│   ├── requirements_zeta_global.txt
│   ├── requirements_zeta_ia.txt
│   └── requirements_zeta_system.txt
├── Riemann_Lab.wiki
│   ├── ✏️-exercices
│   │   ├── 📚-cours
│   │   │   ├── 🔢-niveau-0-prerequis.md
│   │   │   ├── 📈-niveau-1-series.md
│   │   │   ├── 🌀-niveau-2-analyse-complexe.md
│   │   │   ├── 🎯-niveau-3-gamma-dirichlet.md
│   │   │   ├── 🏆-niveau-5-expert.md
│   │   │   └── ζ-niveau-4-zeta.md
│   │   ├── 📝-exo-niveau-0.md
│   │   └── 📝-exo-niveau-1.md
│   ├── 📐-formules
│   │   ├── 🎬-animations.md
│   │   └── 📋-formulaire-zeta.md
│   ├── arbre_dossiers_projet.md
│   ├── Étape-1-–-Calcul-des-zéros-non-triviaux.md
│   ├── 🧭-Guide-Git-GitHub.md
│   ├── 🖥️-Guide-VSCode-Bonnes-Pratiques.md
│   ├── handoff.md
│   ├── Home.md
│   ├── 🔬-Interprétation-des-résultats-de-tests.md
│   ├── knowledge_base_obj2.md
│   ├── 📋-methode.md
│   ├── 🗺️-parcours-complet.md
│   ├── 📚-Partie-1-_-La-Théorie-Étape 1.md
│   ├── Phase-Optimisation-_-compute_zeros_v3.md
│   ├── rapport_validation_T10000.md
│   ├── SKILL.md
│   ├── SKILL_phase_c.md
│   ├── 📐-Tableau-Symboles-Mathématiques.md
│   └── 🧮-WIKI‐-Projet-Zêta.md
├── scripts
│   ├── arbre_projet_zeta_L2_20260521.md
│   ├── arbre_projet_zeta_L2_20260521.txt
│   ├── arbre_projet_zeta_L7_20260521.txt
│   ├── gen_arbre.sh
│   ├── install_zeta_complete.sh
│   ├── monitor2.sh
│   ├── requirements_zeta.sh
│   ├── run_computation.sh
│   └── setup_ollama_final.sh
├── src
│   ├── calculs
│   │   ├── optimisation
│   │   │   ├── calculs
│   │   │   │   ├── benchmark_20260513_204249
│   │   │   │   │   └── zeros_cpu_20260513_204249.csv
│   │   │   │   ├── benchmark_20260513_204252
│   │   │   │   │   └── zeros_batch_cpu_20260513_204252.csv
│   │   │   │   ├── benchmark_20260513_204259
│   │   │   │   │   └── zeros_batch_gpu_20260513_204259.csv
│   │   │   │   ├── benchmark_20260513_210949
│   │   │   │   │   └── zeros_cpu_20260513_210949.csv
│   │   │   │   ├── benchmark_20260513_210951
│   │   │   │   │   └── zeros_batch_cpu_20260513_210951.csv
│   │   │   │   ├── benchmark_20260513_210956
│   │   │   │   │   └── zeros_batch_gpu_20260513_210956.csv
│   │   │   │   ├── benchmark_20260513_213332
│   │   │   │   │   └── zeros_cpu_20260513_213332.csv
│   │   │   │   ├── benchmark_20260513_214839
│   │   │   │   │   └── zeros_batch_cpu_20260513_214839.csv
│   │   │   │   ├── benchmark_20260516_143725
│   │   │   │   │   └── zeros_batch_gpu_20260516_143725.csv
│   │   │   │   ├── benchmark_20260516_143905
│   │   │   │   │   └── zeros_batch_cpu_20260516_143905.csv
│   │   │   │   ├── benchmark_20260516_160449
│   │   │   │   │   └── zeros_batch_cpu_20260516_160449.csv
│   │   │   │   ├── benchmark_20260516_173942
│   │   │   │   │   └── zeros_batch_gpu_20260516_173942.csv
│   │   │   │   ├── benchmark_20260516_180214
│   │   │   │   │   └── zeros_batch_cpu_20260516_180214.csv
│   │   │   │   ├── v3_T10000_20260510_210550
│   │   │   │   │   ├── zeros_parallel_T10000_20260510_210550.csv
│   │   │   │   │   ├── zeros_v3_T10000_20260510_210550.csv
│   │   │   │   │   └── zeros_v3_T10000_20260510_210550.png
│   │   │   │   ├── v3_T10000_20260516_230419
│   │   │   │   │   ├── execution_v3_T10000_20260516_230419.log
│   │   │   │   │   ├── zeros_parallel_T10000_20260516_230419.csv
│   │   │   │   │   ├── zeros_v3_T10000_20260516_230419.csv
│   │   │   │   │   └── zeros_v3_T10000_20260516_230419.png
│   │   │   │   ├── v3_T10000_20260517_001316
│   │   │   │   │   ├── execution_v3_T10000_20260517_001316.log
│   │   │   │   │   ├── zeros_parallel_T10000_20260517_001316.csv
│   │   │   │   │   ├── zeros_v3_T10000_20260517_001316.csv
│   │   │   │   │   └── zeros_v3_T10000_20260517_001316.png
│   │   │   │   ├── v3_T10000_20260517_023027
│   │   │   │   │   ├── execution_v3_T10000_20260517_023027.log
│   │   │   │   │   ├── zeros_parallel_T10000_20260517_023027.csv
│   │   │   │   │   ├── zeros_v3_T10000_20260517_023027.csv
│   │   │   │   │   └── zeros_v3_T10000_20260517_023027.png
│   │   │   │   ├── v3_T1000_20260510_204344
│   │   │   │   │   ├── zeros_parallel_T1000_20260510_204344.csv
│   │   │   │   │   ├── zeros_v3_T1000_20260510_204344.csv
│   │   │   │   │   └── zeros_v3_T1000_20260510_204344.png
│   │   │   │   ├── v3_T1000_20260511_210552
│   │   │   │   │   ├── execution_v3_T1000_20260511_210552.log
│   │   │   │   │   ├── zeros_parallel_T1000_20260511_210552.csv
│   │   │   │   │   ├── zeros_v3_T1000_20260511_210552.csv
│   │   │   │   │   └── zeros_v3_T1000_20260511_210552.png
│   │   │   │   └── v3_T1000_20260511_212709
│   │   │   │       ├── execution_v3_T1000_20260511_212709.log
│   │   │   │       ├── zeros_parallel_T1000_20260511_212709.csv
│   │   │   │       ├── zeros_v3_T1000_20260511_212709.csv
│   │   │   │       └── zeros_v3_T1000_20260511_212709.png
│   │   │   ├── no batch_version
│   │   │   │   ├── parallel_scanner.py
│   │   │   │   └── riemann_siegel.py
│   │   │   ├── __pycache__
│   │   │   │   ├── parallel_scanner.cpython-312.pyc
│   │   │   │   ├── riemann_siegel_batch.cpython-312.pyc
│   │   │   │   ├── riemann_siegel.cpython-312.pyc
│   │   │   │   ├── theta_rapide.cpython-312.pyc
│   │   │   │   └── turing_validation.cpython-312.pyc
│   │   │   ├── benchmark_15min.py
│   │   │   ├── compute_zeros_v3.py
│   │   │   ├── __init__.py
│   │   │   ├── parallel_scanner.py
│   │   │   ├── riemann_siegel_batch.py
│   │   │   ├── theta_rapide.py
│   │   │   └── turing_validation.py
│   │   ├── __pycache__
│   │   │   ├── __init__.cpython-312.pyc
│   │   │   └── zeros_finder.cpython-312.pyc
│   │   ├── calcul_zeta.py
│   │   ├── compute_zeros_v1.py
│   │   ├── compute_zeros_v2.py
│   │   ├── demo_complete.py
│   │   ├── __init__.py
│   │   ├── verification.py
│   │   └── zeros_finder.py
│   ├── ia
│   │   ├── ia_zeta.py
│   │   └── __init__.py
│   ├── monitoring
│   │   ├── logger_config1.py
│   │   └── logger_config.py
│   ├── __pycache__
│   │   ├── __init__.cpython-312.pyc
│   │   └── main.cpython-312.pyc
│   ├── tests
│   │   ├── archive
│   │   │   ├── interpreation_test_A
│   │   │   │   └── T40zero
│   │   │   │       ├── zeros_zeta_Exec_T40_20260421_190821.png
│   │   │   │       ├── zeros_zeta_T40_20260421_190235.csv
│   │   │   │       └── zeros_zeta_T40_20260421_190235.png
│   │   │   ├── output_A
│   │   │   │   ├── riemann_zeros.csv
│   │   │   │   └── zeros_riemann.png
│   │   │   ├── zeros_zeta.csv
│   │   │   ├── zeros_zeta.png
│   │   │   ├── zeros_zeta_T10000_20260419_054831.csv
│   │   │   ├── zeros_zeta_T10000_20260419_054831.png
│   │   │   ├── zeros_zeta_T10000_20260419_054845.csv
│   │   │   ├── zeros_zeta_T10000_20260419_054845.png
│   │   │   ├── zeros_zeta_T1000_20260422_004434.csv
│   │   │   ├── zeros_zeta_T1000_20260422_004434.png
│   │   │   ├── zeros_zeta_T1000_20260422_005133.csv
│   │   │   ├── zeros_zeta_T1000_20260422_005133.png
│   │   │   ├── zeros_zeta_T1000_20260422_005234.csv
│   │   │   ├── zeros_zeta_T1000_20260422_005234.png
│   │   │   ├── zeros_zeta_T1000_20260422_005308.csv
│   │   │   ├── zeros_zeta_T1000_20260422_005308.png
│   │   │   ├── zeros_zeta_T100_20260419_014945.csv
│   │   │   ├── zeros_zeta_T100_20260419_014945.png
│   │   │   ├── zeros_zeta_T20000_20260419_055346.csv
│   │   │   ├── zeros_zeta_T20000_20260419_055346.png
│   │   │   ├── zeros_zeta_T200_20260421_185331.csv
│   │   │   ├── zeros_zeta_T200_20260421_185331.png
│   │   │   ├── zeros_zeta_T20_20260419_014813.csv
│   │   │   ├── zeros_zeta_T20_20260421_190155.csv
│   │   │   ├── zeros_zeta_T40_20260421_190235.csv
│   │   │   ├── zeros_zeta_T40_20260421_190235.png
│   │   │   ├── zeros_zeta_T500_20260419_054055.csv
│   │   │   ├── zeros_zeta_T500_20260419_054055.png
│   │   │   ├── zeros_zeta_T500_20260422_000359.csv
│   │   │   ├── zeros_zeta_T500_20260422_000359.png
│   │   │   ├── zeros_zeta_T500_20260422_003253.csv
│   │   │   └── zeros_zeta_T500_20260422_003253.png
│   │   ├── cours
│   │   │   ├── exo2_rotation_theta.png
│   │   │   ├── n0_animation_cerle.py
│   │   │   ├── n0_animation_eitheta_t_cerle.py
│   │   │   ├── n0_complexe_exemple.py
│   │   │   ├── n1_animation_approxim_taylor.py
│   │   │   ├── n1_animation_convergence_zeta_2.py
│   │   │   ├── n1_animation_ exploration_zeta.py
│   │   │   ├── n1_animation_suite.py
│   │   │   ├── n1_animation_vitesse_convergence_zeta_2.py
│   │   │   ├── n2_animation_intégration_ numérique_contour .py
│   │   │   ├── n2_animation_vérif_conditions_ Cauchy-Riemann.py
│   │   │   ├── n2_animation_visualisation_gama.py
│   │   │   ├── n2_ Prolongement_série.py
│   │   │   ├── n2_visualisation du prolongement.py
│   │   │   ├── n2_visualisation_zeta_sur_tout_C.py
│   │   │   ├── n3_ Produit_eulériene.py
│   │   │   ├── n3_ visualisation_produit_ eulérien_et_convergence.py
│   │   │   ├── n3_ visualisation_transformée_Mellin.py
│   │   │   ├── n3_ visualisation_vérification_equation_fonctionnelle.py
│   │   │   ├── n4_visualisation_calcul _et_tracé_ de_ Z.py
│   │   │   ├── n4_visualisation_densité_et _répartition_ zéros.py
│   │   │   ├── n4_visualisation_formule de Riemann-Siegel_recherche_de_ zéros.py
│   │   │   ├── n4_visualisation_visualisation_des_zéros.py
│   │   │   ├── n5_visualisation_calcul_fonctions_L .py
│   │   │   ├── n5_visualisation_formule _explicite_ reconstruction_de_Phy.py
│   │   │   ├── n5_visualisation_PRNG_ test_uniformité.py
│   │   │   ├── n5_visualisation_statistiques_ GUE_vs_ zéros_zeta.py
│   │   │   ├── niveau0_cercle_unite.png
│   │   │   ├── niveau1_suites.png
│   │   │   ├── niveau1_taylor_euler.png
│   │   │   ├── niveau1_zeta2_convergence.png
│   │   │   ├── niveau1_zeta_exploration.png
│   │   │   ├── niveau2_holomorphie.png
│   │   │   ├── niveau2_prolongement.png
│   │   │   ├── niveau2_zeta_bande_critique.png
│   │   │   ├── niveau3_gamma.png
│   │   │   ├── niveau3_xi.png
│   │   │   ├── niveau4_hardy_Z.png
│   │   │   ├── niveau4_riemann_siegel.png
│   │   │   ├── niveau4_zeros.png
│   │   │   └── niveau5_gue_montgomery.png
│   │   ├── deep_dev
│   │   ├── interpreation_test
│   │   │   └── T40zero
│   │   │       ├── zeros_zeta_Exec_T40_20260421_190821.png
│   │   │       ├── zeros_zeta_T40_20260421_190235.csv
│   │   │       └── zeros_zeta_T40_20260421_190235.png
│   │   ├── kimi_dev
│   │   │   └── src
│   │   │       ├── parallel_scanner.py
│   │   │       ├── riemann_siegel.py
│   │   │       └── turing_validation.py
│   │   ├── output
│   │   │   ├── riemann_zeros.csv
│   │   │   └── zeros_riemann.png
│   │   ├── perplex_dev
│   │   │   └── src
│   │   ├── compute_zeros_test_error1_corr1.py
│   │   ├── compute_zeros_test_error1.py
│   │   ├── compute_zeros_test_error2.py
│   │   ├── factorielle_ gamma_ zeta .py
│   │   └── prng_zeta_aleatoire.py
│   ├── utils
│   │   ├── config_loader1.py
│   │   ├── config_loader.py
│   │   ├── cpu_temp_monitor.py
│   │   ├── __init__.py
│   │   ├── nohup.out
│   │   └── transform_svg_to_png.py
│   ├── visualisation
│   │   ├── plots1.py
│   │   └── plots.py
│   ├── __init__.py
│   └── main.py
├── CLAUDE.md
├── CONTRIBUTING.md
└── README.md
```
