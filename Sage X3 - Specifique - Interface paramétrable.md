# Création d'une Interface Paramétrable FloLine dans Sage X3

## Objectif

Créer une nouvelle interface d'export de données dans le spécifique FloLine en utilisant :

- Une entrée dans la table diverse **1153 - Type interface**
- Une entrée dans la table diverse **1154 - Fichiers à exporter**
- Un paramétrage dans **Interface paramétrable**

---

# Architecture

La relation entre les tables est la suivante :

```text
Table 1153 (Type interface)
        |
        | 1 -> N
        |
Table 1154 (Fichiers à exporter)
        |
        |
Paramétrage Interface
```

Exemple standard :

```text
1153
-----
YCR = Interface CRM

1154
-----
00025 = Clients
Dépendance = YCR

Paramétrage
-----------
Type interface = YCR
Flux = 00025
```

---

# Étape 1 : Créer le Type d'Interface

Menu :

```text
Développement
→ Dictionnaire données
→ Tables diverses
```

Ouvrir la table :

```text
1153 - Type interface
```

Créer une nouvelle ligne :

| Champ | Valeur |
|---------|---------|
| Code | ZTS |
| Intitulé | Interface Test |
| Intitulé court | ZTS |

Exemple :

```text
Code : ZTS
Libellé : Interface Test
```

Enregistrer.

---

# Étape 2 : Créer le Flux d'Export

Menu :

```text
Développement
→ Dictionnaire données
→ Tables diverses
```

Ouvrir :

```text
1154 - Fichiers à exporter
```

Créer une nouvelle ligne :

| Champ | Valeur |
|---------|---------|
| Code | 00117 |
| Intitulé | Clients Test |
| Dépendance | ZTS |

Exemple :

```text
Code        : 00117
Intitulé    : Clients Test
Dépendance  : ZTS
```

⚠️ La dépendance doit obligatoirement correspondre à un code existant dans la table 1153.

---

# Étape 3 : Vérifier la Cohérence

La relation suivante doit être respectée :

```text
1153
-----
ZTS

1154
-----
00117
Dépendance = ZTS
```

Si ce n'est pas le cas, l'erreur suivante apparaît :

```text
00025 ne dépend pas de ZTS
```

Cette erreur signifie que le flux choisi appartient à un autre type d'interface.

Exemple :

```text
00025 -> YCR

et non

00025 -> ZTS
```

---

# Étape 4 : Créer le Paramétrage

Menu :

```text
Interface paramétrable
→ Paramétrage
```

Créer un nouvel enregistrement :

| Champ | Valeur |
|---------|---------|
| Identifiant | ZTS |
| Flux | 00117 |
| Nom fichier | CLIENTS |
| Objet | (selon besoin) |

---

# Étape 5 : Définir le Modèle

Renseigner :

```text
Modèle
Script TRT
Type de fichier
Séparateurs
Structure des colonnes
Critères
```

Selon le format attendu :

- CSV
- TXT
- Fixe
- XML
- Autre spécifique FloLine

---

# Étape 6 : Tester l'Export

Lancer :

```text
Interface Paramétrable
→ Exécution
```

Sélectionner :

```text
Interface : ZTS
Flux : 00117
```

Vérifier :

- Génération du fichier
- Emplacement de sortie
- Format des données
- Trace d'exécution

---

# Erreurs Fréquentes

## 00025 ne dépend pas de ZTS

Cause :

```text
Flux 00025
Dépendance = YCR

Interface = ZTS
```

Correction :

Créer un flux dédié dans la table 1154 :

```text
00117
Dépendance = ZTS
```

---

## Flux absent de la sélection

Vérifier :

```text
Table 1154
```

et la valeur :

```text
Actif = Oui
```

si le spécifique le gère.

---

## Interface absente de la sélection

Vérifier :

```text
Table 1153
```

et l'activation éventuelle des codes activités associés.

---

# Exemple Complet

## Table 1153

```text
ZTS
Interface Test
```

## Table 1154

```text
00117
Clients Test
Dépendance = ZTS
```

## Paramétrage

```text
Identifiant : ZTS
Flux        : 00117
Nom fichier : CLIENTS
```

La relation est alors valide :

```text
ZTS
 └── 00117
      └── Paramétrage Interface
```

et l'interface pourra être créée sans erreur de dépendance.