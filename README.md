# 🚛 TransFleet — Plateforme Intelligente de Gestion de Flotte et Logistique

**TransFleet** est une application web Full-Stack moderne conçue pour les entreprises de transport et de logistique au Maroc. Elle permet le suivi géolocalisé des véhicules en temps réel, la gestion des missions interurbaines, le suivi de la consommation de carburant et du kilométrage, ainsi que la planification automatisée des maintenances et des échéances administratives.

## ✨ Fonctionnalités Principales

* **🗺️ Suivi Géospatial (GPS Map) :** Visualisation interactive des véhicules et des trajets sur une carte (Leaflet / OpenStreetMap) couvrant les principales villes du Maroc (Casablanca, Tanger, Marrakech, Agadir, Fès, Rabat, Oujda, Tétouan, Laâyoune, Dakhla...).
* **⚙️ Automatisation Métier (Django Signals) :**
  * Lorsqu'une mission passe au statut **En cours**, le véhicule passe automatiquement en statut `en mission` et le chauffeur devient `indisponible`.
  * À la clôture de la mission (**Terminée**), le véhicule et le chauffeur redeviennent `disponibles` automatiquement.
  * Blocage de l'affectation d'un véhicule actuellement en maintenance (`en maintenance`).
* **⛽ Suivi Carburant & Kilométrage :** Calcul automatique de la distance parcourue, de la consommation en litres et du coût total en Dirhams (MAD).
* **🔧 Maintenance & Documents Légaux :** Alertes basées sur le seuil kilométrique (`seuil_maintenance`), gestion des interventions techniques, garages, pièces de rechange et suivi des dates d'expiration (Assurance, Visite Technique, Vignette).
* **👥 Portails Dédiés par Rôle :**
  * **Portail Gestionnaire (`/portal-gestionnaire`) :** Vue d'ensemble de la flotte, rentabilité et gestion des ressources.
  * **Portail Technicien (`/portal-technicien`) :** Suivi des pannes, interventions et coûts de réparation.
  * **Portail Client (`/client-portal`) :** Suivi des expéditions et livraisons en cours.
* **📄 Export PDF & Personnalisation UI :** Génération de rapports téléchargeables au format PDF (`jsPDF`) et personnalisation dynamique des thèmes de couleurs (`ThemeCustomizer`).

## 🛠️ Stack Technique

### Frontend
* **Framework :** Next.js 14 (App Router) & React 18
* **Styling & Animations :** Tailwind CSS, Framer Motion, Lucide Icons
* **Cartographie & Export :** React-Leaflet, Leaflet, jsPDF, jsPDF-AutoTable

### Backend & Base de Données
* **Framework :** Python, Django 5, Django REST Framework (DRF)
* **Base de données :** PostgreSQL (Supabase) / SQLite (développement local)
* **Sécurité & API :** Django CORS Headers, Django Signals

## 🚀 Installation et Démarrage

### 1. Lancer le Backend (Django REST API)
Accédez au dossier `backend` et installez les dépendances :

```bash
cd backend
python3 -m venv venv
source venv/bin/activate  # Sur Linux/Mac (ou venv\Scripts\activate sur Windows)
pip install -r requirements.txt
```

Configurez vos variables d'environnement (base de données et `SECRET_KEY`), appliquez les migrations et lancez le serveur :

```bash
python3 manage.py migrate
python3 manage.py createsuperuser
python3 manage.py runserver
```

L'API sera accessible sur : `http://127.0.0.1:8000/api/`

### 2. Lancer le Frontend (Next.js)
Dans un nouveau terminal, accédez au dossier `frontend` :

```bash
cd frontend
npm install --legacy-peer-deps
npm run dev
```

L'application sera accessible sur : `http://localhost:3000`

## 📂 Architecture du Projet

```text
Transfleet-main/
├── backend/                  # API REST Django
│   ├── api/                  # Modèles, Serializers, Vues et Routes
│   │   ├── models.py         # Modèles (Vehicle, Driver, Mission, Maintenance) + Signals
│   │   ├── serializers.py    # Sérialisation JSON
│   │   └── views.py          # Endpoints API
│   ├── config/               # Configuration Django & Base de données
│   └── requirements.txt      # Dépendances Python
│
└── frontend/                 # Application Web Next.js
    ├── app/                  # Pages (Dashboard, Missions, Vehicles, Portals...)
    ├── components/           # Composants UI (GPSMap, Sidebar, ThemeCustomizer...)
    └── lib/                  # Client API & utilitaires
```