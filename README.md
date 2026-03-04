# Python vodič

Kratak vodič kroz osnove Python-a sa Jupyter sveskama: promenljive, tipovi, kontrola toka, funkcije, klase i još mnogo toga. Glavni notebook je na srpskom (*Osnove Python-a*).

## Preduslovi

- **Python 3.8+** instaliran na sistemu  
- **VS Code** (preporučeno) ili bilo koji editor koji podržava Jupyter sveske

---

## 1. Kreiranje virtuelnog okruženja (venv)

Venv drži zavisnosti ovog projekta odvojene od sistemskog Python-a.

### Kreiraj venv

Iz korena projekta (`python-guide/`), pokreni:

```bash
python3 -m venv venv
```

Time se kreira folder `venv` sa izolovanim Python okruženjem.

### Aktiviraj venv

**macOS / Linux:**

```bash
source venv/bin/activate
```

**Windows (Command Prompt):**

```cmd
venv\Scripts\activate.bat
```

**Windows (PowerShell):**

```powershell
venv\Scripts\Activate.ps1
```

Kada je aktivan, prompt obično počinje sa `(venv)`.

### Deaktiviraj venv

Kada završiš rad u ovom projektu:

```bash
deactivate
```

---

## 2. Instalacija zavisnosti

Sa **aktiviranim** venv-om instaliraj zavisnosti projekta:

```bash
pip install -r requirements.txt
```

Time se instaliraju Jupyter, IPython, ipykernel i ostali paketi potrebni za pokretanje sveski.

---

## 3. Podešavanje VS Code-a za Jupyter sveske

### Instalacija Jupyter ekstenzije

Na ovom linku možete videti kako se podešava Jupyter:
[Kako instalirati Jupyter ekstenziju?](https://www.youtube.com/watch?v=suAkMeWJ1yE)
[Jupyter ekstenzija](https://marketplace.visualstudio.com/items?itemName=ms-toolsai.jupyter)

1. Otvori VS Code.
2. Otvori prikaz **Extensions** (ekstenzije):
   - **macOS:** `Cmd + Shift + X`
   - **Windows/Linux:** `Ctrl + Shift + X`
3. Pretraži **"Jupyter"** (autor: Microsoft).
4. Klikni **Install** na **Jupyter** ekstenziji (izdavač: Microsoft).

Po želji instaliraj i **Python** (Microsoft) ako ga nemaš — poboljšava podršku za Python i sveske.

### Izbor ispravnog Python interpretera

1. Otvori neki fajl `.ipynb` iz foldera `notebooks/`.
2. Kada te pita za **Select Kernel**, izaberi **Python Environments**.
3. Izaberi interpreter iz tvog **venv**-a, npr.:
   - `./venv/bin/python` (macOS/Linux), ili  
   - `.\venv\Scripts\python.exe` (Windows).

Kernel možeš promeniti i kasnije preko izbora kernela u gornjem desnom uglu sveske.

### Pokretanje sveski

- Otvori `notebooks/python_osnove.ipynb`.
- Pokreni ćelije sa **Shift + Enter** ili dugmetom za reprodukciju pored svake ćelije.
- Koristi **Run All** u traci sveske da pokreneš celu svesku.

---

## Struktura projekta

```
python-guide/
├── README.md           # Ovaj fajl
├── requirements.txt    # Python zavisnosti
└── notebooks/
    └── python_osnove.ipynb   # Osnove Python-a
```

---

## Brzi početak (rezime)

```bash
# 1. Kreiraj i aktiviraj venv
python3 -m venv venv
source venv/bin/activate   # na Windows-u: venv\Scripts\activate

# 2. Instaliraj zavisnosti
pip install -r requirements.txt

# 3. Otvori VS Code, instaliraj Jupyter ekstenziju, otvori svesku i izaberi venv kao kernel
```

Zatim otvori `notebooks/python_osnove.ipynb` u VS Code-u i pokreni ćelije.
