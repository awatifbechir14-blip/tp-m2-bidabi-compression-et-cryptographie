# TP du M2 BIDABI — compression et cryptographie en Python

Trois travaux pratiques réalisés par **Awatif Bechir Youssouf** en **Master 2 BIDABI** (Université Sorbonne Paris Nord, 2026-2027), dans les cours de mathématiques fondamentales du big data et de cryptographie et sécurité des données.

Chaque notebook suit la même structure : introduction, puis pour chaque question une partie de documentation (méthode), le code, un commentaire des résultats, et une conclusion.

| # | TP | Ce qui est fait | Résultat principal |
|---|---|---|---|
| 1 | [Codage de Huffman](notebooks/01_compression_codage_de_huffman.ipynb) | Fréquences des lettres, entropie, code de Huffman, longueur moyenne, taux de compression et représentation de l'arbre, sur un texte de 2 051 lettres | Entropie de 4,083 bits par lettre ; longueur moyenne de Huffman de 4,113 bits, soit 17,7 % de gain face à un code fixe de 5 bits et 48,6 % face à 8 bits |
| 2 | [Chiffrement monoalphabétique](notebooks/02_chiffrement_monoalphabetique_analyse_des_frequences.ipynb) | Chiffrement par permutation avec une clé dérivée du nom, puis attaque par analyse des fréquences, des mots courts et des bigrammes | Les 26 lettres retrouvées sans connaître la clé, en cinq étapes, sur un texte de 2 063 lettres |
| 3 | [Session TLS](notebooks/03_tls_diffie_hellman_rsa_ecdsa.ipynb) | Diffie-Hellman, RSA et ECDSA codés à la main (test de primalité, Euclide étendu, exponentiation rapide), puis simulation d'une session TLS | Clé secrète commune de Diffie-Hellman K = 740 915 ; signatures RSA et ECDSA avec des nombres de taille réduite |

## Outils

`Python` · `Jupyter` · `matplotlib` · `cryptography` (AES-GCM uniquement, pour la simulation de session TLS) · Diffie-Hellman, RSA et ECDSA codés à la main

## Lancer les notebooks

```bash
pip install jupyter matplotlib cryptography
jupyter notebook notebooks/
```
