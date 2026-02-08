🏃‍♂️ Sprint 0 — Préparation (Installation et setup)

Durée : 2–3 jours

Objectif

Avoir une base Next.js propre, typée, avec UI prête à l’emploi et connectée à Supabase.

Tâches

Initialiser le projet Next.js (TypeScript, Tailwind, App Router, src/)

Configurer ESLint et Prettier pour la qualité du code

Installer shadcn/ui et générer les composants de base

Créer un dépôt GitHub public et faire le premier commit

Configurer Supabase :

Créer la base de données

Créer un projet et configurer l’auth

Tester le serveur local : npm run dev

Livrable

Projet Next.js prêt avec Tailwind + shadcn/ui

Compte Supabase configuré et accessible

Repo GitHub connecté

🏃‍♂️ Sprint 1 — Gestion des offres et CV

Durée : 1 semaine

Objectif

Permettre au recruteur de créer une offre et d’uploader des CV.

Tâches

Page “Créer une offre” : titre, description, compétences attendues

Page “Liste des offres” : voir toutes les offres créées

Page “Uploader un CV” pour chaque offre (PDF)

Stocker les CV dans Supabase Storage

Lier les CV à l’offre dans la base de données

Validation simple côté front (taille fichier, format PDF)

Livrable

Interface fonctionnelle pour créer et lister les offres

Upload des CV opérationnel et stocké dans Supabase

Première version de la DB relationnelle (Offres + Candidats)

🏃‍♂️ Sprint 2 — Analyse CV + génération quiz

Durée : 1 semaine

Objectif

Analyser automatiquement un CV et générer un quiz simple basé sur l’offre.

Tâches

Configurer l’API Gemini 1.5 pour analyser les CV

Créer une fonction “extraire compétences et expériences clés”

Créer un générateur de quiz automatique (5 questions max)

Lier le quiz au CV correspondant dans Supabase

Tester le flux complet : CV → Analyse → Quiz

Afficher un aperçu du quiz côté recruteur

Livrable

CV analysé avec extraction des compétences

Quiz automatique généré pour chaque candidat

Données stockées dans Supabase pour scoring futur

🏃‍♂️ Sprint 3 — Scoring et décision finale

Durée : 1 semaine

Objectif

Fournir un score simple pour décider si le candidat mérite un entretien.

Tâches

Définir un score simple :

Score CV (adéquation avec l’offre)

Score quiz (performance)

Combinaison → Score global /100

Page “Résultats” : montrer score + décision (✅/❌/🟡)

Notification visuelle claire pour le recruteur

Test complet du flux recruteur : offre → CV → quiz → score → décision

Préparer le MVP pour démo / test utilisateur

Livrable

Score calculé et visible

Décision automatique claire

Flux complet testable du MVP

📦 Optionnel : Sprint 4 — UI / Branding MVP

Durée : 3–4 jours

Objectif

Donner une identité SabiHire et préparer la landing page.

Tâches

Appliquer palette de couleurs, logo et typographie

UI épurée pour le dashboard recruteur

Landing page simple : “Nom + phrase clé + Call-to-action”

Vérification responsive (mobile / desktop)

Préparer pour démo investisseurs / test B2B

Livrable

MVP visuellement professionnel et utilisable

Landing page prête pour test utilisateur

💡 Notes importantes

Chaque sprint se termine par un commit GitHub + test local

Chaque fonctionnalité doit être fonctionnelle, pas parfaite

Les sprints 0 à 3 sont le cœur du MVP, sprint 4 est optionnel mais recommandé