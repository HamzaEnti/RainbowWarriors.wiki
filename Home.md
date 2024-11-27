# Benvinguts al projecte RainbowWarriors 🌈

RainbowWarriors és una eina senzilla i eficient per gestionar contrasenyes segures i protegir la informació personal dels usuaris.

## Funcionalitats principals
- Generació de contrasenyes segures.
- Encriptació i desencriptació de dades.
- Emmagatzematge segur d'informació d'usuaris.

## Requisits
- Python 3.8 o superior.
- Llibreries requerides (vegeu **Guia d'ús**).

Inicia amb la **[Guia d'ús](#guia-dús)** per saber com instal·lar i utilitzar l'aplicació.

---

## Guia d'ús

### Instal·lació
1. Clona el repositori:
   ```bash
   git clone https://github.com/username/RainbowWarriors.git
   ```
2. Navega al directori del projecte:
   ```bash
   cd RainbowWarriors
   ```
3. Instal·la les dependències:
   ```bash
   pip install -r requirements.txt
   ```

### Ús
- Executa l'aplicació amb:
   ```bash
   python pass_manager.py
   ```
- Per gestionar contrasenyes, accedeix a la interfície gràfica proporcionada pel fitxer `gui.py`.

Consulta la **[[Documentació tècnica](https://chatgpt.com/c/6747089b-d870-8012-96cc-5b78bbfa6737#documentaci%C3%B3-t%C3%A8cnica)](#documentació-tècnica)** per a més detalls sobre els mòduls del projecte.

---

## Documentació tècnica

### Arquitectura
El projecte està estructurat amb els següents mòduls:
- **authentication.py**: Maneja l'autenticació d'usuaris.
- **general_storage.py**: Emmagatzematge d'informació.
- **pass_generator.py**: Genera contrasenyes segures.
- **pass_encryption.py / pass_decypt.py**: Mòduls de xifrat i desencriptació.

### Estructura de carpetes
```
- /RainbowWarriors
  - README.md
  - authentication.py
  - general_storage.py
  - pass_manager.py
  - gui.py
```

### Flux de treball
1. L'usuari introdueix credencials a través de `authentication.py`.
2. Les contrasenyes es generen o emmagatzemen amb `pass_manager.py`.
3. Les dades es xifren/desxifren amb `pass_encryption.py` i `pass_decypt.py`.

---
