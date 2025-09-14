# Le.Talk - Plateforme de Conversation Anonyme

## 🌍 Slogan Unique
**"Ici on ne parle pas avec l'IA mais avec le monde en toutes libertés sans être jugés. Envoyez un message et on vous répondra."**

## 📋 Description
Le.Talk est une plateforme SaaS révolutionnaire qui permet aux utilisateurs du monde entier de se connecter et de parler anonymement sans être jugés. Contrairement aux chatbots et à l'IA, Le.Talk met en relation de vraies personnes pour des conversations authentiques et bienveillantes.

## ✨ Fonctionnalités Principales

### 🔐 Anonymat Garanti
- Pseudo personnalisé
- Icônes d'animaux ou de fruits pour l'anonymat
- Aucune photo personnelle requise
- Conversations privées et sécurisées

### 🌍 Communauté Mondiale
- Support multilingue (7 langues)
- Matching avec des personnes du monde entier
- Algorithme intelligent de correspondance
- Respect des différences culturelles

### ⏰ Système de Temps Flexible
- **1 heure gratuite** pour chaque conversation
- Prolongation de 3 heures supplémentaires
- Forfait journée (100 FR CFA) pour conversations illimitées
- Gestion intelligente du temps

### 👑 Pass VIP (1000 FR/mois)
- Choix du genre de l'interlocuteur
- Conversations privilégiées
- Support premium
- Priorité dans le matching
- **1 mois gratuit** à l'essai

### 🛡️ Sécurité et Modération
- Système de signalement intégré
- Modération des contenus inappropriés
- Protection contre le harcèlement
- Respect des règles de la communauté

## 🚀 Technologies Utilisées

### Frontend
- **React 18** avec Vite
- **React Router** pour la navigation
- **React Hook Form** pour les formulaires
- **React Hot Toast** pour les notifications
- **Lucide React** pour les icônes
- **Socket.IO Client** pour le temps réel
- **i18next** pour l'internationalisation

### Backend
- **FastAPI** (Python)
- **SQLAlchemy** pour l'ORM
- **PostgreSQL** comme base de données
- **Redis** pour le cache et les sessions
- **Socket.IO** pour les conversations temps réel
- **JWT** pour l'authentification
- **Celery** pour les tâches asynchrones

### Infrastructure
- **Docker** pour la containerisation
- **Nginx** comme reverse proxy
- **Let's Encrypt** pour SSL
- **Paystack** pour les paiements

## 🏗️ Architecture

```
segrayeur/
├── frontend/                 # Application React
│   ├── src/
│   │   ├── components/      # Composants réutilisables
│   │   ├── pages/          # Pages de l'application
│   │   ├── contexts/       # Contextes React (Auth, Langue)
│   │   └── utils/          # Utilitaires
├── backend/                 # API FastAPI
│   ├── models.py           # Modèles de données
│   ├── schemas.py          # Schémas Pydantic
│   ├── main.py             # Point d'entrée API
│   └── database.py         # Configuration DB
└── docker-compose.yml      # Configuration Docker
```

## 🚀 Installation et Démarrage

### Prérequis
- Node.js 18+
- Python 3.9+
- PostgreSQL 13+
- Redis 6+

### 1. Cloner le projet
```bash
git clone https://github.com/votre-username/segrayeur.git
cd segrayeur
```

### 2. Configuration Backend
```bash
cd backend
pip install -r requirements.txt
cp env.example .env
# Modifier les variables dans .env
```

### 3. Configuration Base de Données
```bash
# Créer la base de données PostgreSQL
createdb segrayeur

# Exécuter les migrations
alembic upgrade head
```

### 4. Configuration Frontend
```bash
cd ../frontend
npm install
```

### 5. Démarrer l'application
```bash
# Terminal 1 - Backend
cd backend
uvicorn main:app --reload

# Terminal 2 - Frontend
cd frontend
npm run dev
```

L'application sera accessible sur `http://localhost:3000`

## 📱 Pages et Fonctionnalités

### 🏠 Page d'Accueil
- Slogan unique et accrocheur
- Présentation des fonctionnalités
- Call-to-action pour l'inscription
- Design moderne et responsive

### 📝 Inscription/Connexion
- Formulaire d'inscription complet
- Sélection d'icônes d'anonymat
- Choix des langues parlées (max 2)
- Système de réinitialisation de mot de passe

### 🎛️ Dashboard Utilisateur
- Interface intuitive et moderne
- Statistiques personnelles
- Lancement de conversations
- Accès rapide aux fonctionnalités

### 💬 Système de Chat
- Interface de messagerie en temps réel
- Timer de conversation
- Système de signalement
- Gestion des paiements

### 👤 Profil Utilisateur
- Modification des informations
- Gestion des préférences
- Changement de mot de passe
- Sélection d'icônes

### 📊 Statistiques
- Nombre de conversations
- Messages envoyés
- Temps d'activité
- Réalisations et badges

### 📜 Historique
- Liste des conversations passées
- Résumés des échanges
- Système de recherche et filtres
- Gestion de l'historique

### 👑 Pass VIP
- Présentation des avantages
- Système de paiement
- Gestion des abonnements
- FAQ détaillée

## 🌐 Internationalisation

L'application supporte 7 langues :
- 🇫🇷 Français
- 🇺🇸 Anglais
- 🇪🇸 Espagnol
- 🇵🇹 Portugais
- 🇩🇪 Allemand
- 🇨🇳 Mandarin
- 🇸🇦 Arabe

## 💳 Système de Paiement

- **Paystack** pour les paiements
- Support de multiples devises
- Conversion automatique (1000 FR = ~1.5€)
- Paiements sécurisés
- Gestion des abonnements

## 🔒 Sécurité

- Authentification JWT
- Chiffrement des mots de passe (bcrypt)
- Validation des données (Pydantic)
- Protection CORS
- Rate limiting
- Modération automatique

## 📈 Roadmap

### Phase 1 (Actuelle)
- ✅ MVP complet
- ✅ Système d'authentification
- ✅ Conversations temps réel
- ✅ Pass VIP
- ✅ Multilingue

### Phase 2 (Prochaine)
- 🔄 Notifications push
- 🔄 Application mobile
- 🔄 Système de matching avancé
- 🔄 Analytics avancées

### Phase 3 (Future)
- 📅 IA pour la modération
- 📅 Système de recommandations
- 📅 Intégrations tierces
- 📅 API publique

## 🤝 Contribution

Les contributions sont les bienvenues ! Pour contribuer :

1. Fork le projet
2. Créer une branche feature (`git checkout -b feature/AmazingFeature`)
3. Commit vos changements (`git commit -m 'Add some AmazingFeature'`)
4. Push vers la branche (`git push origin feature/AmazingFeature`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 📞 Support

- 📧 Email: support@segrayeur.com
- 📱 Téléphone: +33 1 23 45 67 89
- 💬 Chatbot intégré sur le site
- 📖 Documentation complète

## 🙏 Remerciements

Merci à tous les contributeurs et à la communauté qui rend ce projet possible !

---

**Segrayeur** - Parlez au monde en toute liberté, sans être jugé. 🌍💬
