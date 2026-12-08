# TP 17 : Comparer JSON, XML et Protobuf avec Node.js

> **Cours :** Architecture Microservices : Conception, Déploiement et Orchestration  
> **Auteur :** Moad Moussaoui

---

## 🎯 Objectifs du TP

1. Créer un projet Node.js minimal (`json-xml-protobuf-lab`) avec `xml-js` et `protobufjs`.
2. Définir un schéma Protobuf 3 dans [`employee.proto`](employee.proto) (`Employee`, `Employees`).
3. Sérialiser la même liste d'employés (`Ali`, `Kamal`, `Amal`) en **JSON**, **XML** et **Protobuf** dans [`index.js`](index.js).
4. Écrire les 3 fichiers générés (`data.json`, `data.xml`, `data.proto`), mesurer leur taille exacte en octets et chronométrer les temps d'encodage et de décodage.

---

## 📊 Résultats Observés (`node index.js`)

![Benchmark JSON XML Protobuf](docs/images/01-benchmark-json-xml-protobuf.png)

| Format | Fichier | Taille (octets) | Encodage | Décodage | Remarque |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **XML** | `data.xml` | **224 octets** | `2.406 ms` | `8.323 ms` | Verbeux (balises répétées) |
| **JSON** | `data.json` | **127 octets** | `0.109 ms` | `0.039 ms` | Lisible, plus léger que XML |
| **Protobuf** | `data.proto` | **41 octets** | `1.500 ms` | `1.227 ms` | **Format binaire le plus compact (-81.7% vs XML, -67.7% vs JSON)** |

---

## 🚀 Exécution

```bash
# 1. Installer les dépendances
npm install

# 2. Exécuter le script de comparaison
node index.js
```
