# 🚛 TransFleet — Plateforme Intelligente de Gestion de Flotte et Logistique

**TransFleet** est une application web Full-Stack moderne conçue pour les entreprises de transport et de logistique au Maroc. Elle permet le suivi géolocalisé des véhicules en temps réel, la gestion des missions interurbaines, le suivi de la consommation de carburant et du kilométrage, ainsi que la planification automatisée des maintenances et des échéances administratives.

---

## 📸 Aperçu de l'application (Captures d'écran)

> **💡 Note :** Placez vos captures d'écran dans le dossier `screenshots/` à la racine du projet avec les noms suivants pour qu'elles s'affichent automatiquement :

### 1. Tableau de bord & Carte GPS Interactive (`/dashboard`)
![Tableau de bord et carte GPS](screenshots/dashboard.png)
*Suivi en temps réel de la position des véhicules sur la carte du Maroc et statistiques globales de la flotte.*

### 2. Gestion des Missions & Trajets (`/missions`)
![Gestion des missions](screenshots/missions.png)
*Planification des trajets entre les villes, affectation des chauffeurs/véhicules et calcul automatique du coût et de la consommation de carburant.*

### 3. Maintenance & Échéances Légales (`/maintenance` & `/vehicles`)
![Maintenance et véhicules](screenshots/maintenance.png)
*Alertes automatiques de seuil kilométrique, suivi des pièces de rechange, assurances, visites techniques et vignettes.*

### 4. Portails Multi-Rôles (`/client-portal` & `/portal-technicien`)
![Portails utilisateurs](screenshots/portals.png)
*Espaces dédiés pour le Gestionnaire, le Technicien et le Client avec exportation des rapports en PDF.*

---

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

---

## 🛠️ Stack Technique

### Frontend
* **Framework :** Next.js 14 (App Router) & React 18
* **Styling & Animations :** Tailwind CSS, Framer Motion, Lucide Icons
* **Cartographie & Export :** React-Leaflet, Leaflet, jsPDF, jsPDF-AutoTable

### Backend & Base de Données
* **Framework :** Python, Django 5, Django REST Framework (DRF)
* **Base de données :** PostgreSQL (Supabase) / SQLite (développement local)
* **Sécurité & API :** Django CORS Headers, Django Signals

---

## 🚀 Installation et Démarrage

### 1. Lancer le Backend (Django REST API)

Accédez au dossier `backend` et installez les dépendances :

```bash
cd backend
python -m venv venv
source venv/bin/activate  # Sur Linux/Mac (ou venv\Scripts\activate sur Windows)
pip install -r requirements.txt
```

Configurez vos variables d'environnement (base de données et `SECRET_KEY`), appliquez les migrations et lancez le serveur :

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

L'API sera accessible sur : `http://127.0.0.1:8000/api/`

### 2. Lancer le Frontend (Next.js)

Dans un nouveau terminal, accédez au dossier `frontend` :

```bash
cd frontend
npm install
npm run dev
```

L'application sera accessible sur : `http://localhost:3000`

---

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
├── frontend/                 # Application Web Next.js
│   ├── app/                  # Pages (Dashboard, Missions, Vehicles, Portals...)
│   ├── components/           # Composants UI (GPSMap, Sidebar, StatCard, ThemeCustomizer...)
│   └── lib/                  # Client API & utilitaires
│
└── screenshots/              # Captures d'écran de l'application
```