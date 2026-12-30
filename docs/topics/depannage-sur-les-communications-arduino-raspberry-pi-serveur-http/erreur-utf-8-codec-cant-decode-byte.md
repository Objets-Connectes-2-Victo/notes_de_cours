---
title: "Erreur « 'utf-8' codec can't decode byte »"
---

# Erreur « 'utf-8' codec can't decode byte »

## Problème :

Lorsque vous lancez un programme Python qui doit recevoir des informations d'un Arduino, vous recevez un message du genre « 'utf-8' codec can't decode byte 0xff in position 2: invalid start byte ».

## Contexte :

- Python 3.8.5

## Cause possible :

Des données en provenance du Arduino utilisent un encodage différent de celui utilisé pour les décoder.

## Solution proposée :

Essayez un encodage différent, par exemple `iso-8859-1`.

```python title="Python"
info = valeur_recue.decode('iso-8859-1')
```
