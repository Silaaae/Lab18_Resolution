# Lab18_Resolution

Étape 1 — Analyse statique avec JADX
J'ai ouvert l'APK dans JADX pour lire le code Java décompilé
<img width="1907" height="1022" alt="image" src="https://github.com/user-attachments/assets/4c37bf06-2558-4f08-bebe-a9baec768ba5" />
. J'ai identifié une méthode Password() dans MainActivity qui construit un mot de passe en combinant des chaînes statiques depuis strings.xml et une partie aléatoire générée par du code natif (libfirestorm.so)
<img width="1102" height="507" alt="image" src="https://github.com/user-attachments/assets/290b7f90-bd13-4f28-8212-8639aa94e930" />

Étape 2 — Préparation de l'environnement
J'ai configuré un émulateur Android Studio sans Google Play, qui est rooté par défaut (uid=0). J'ai ensuite poussé frida-server sur l'émulateur et lancé le serveur en arrière-plan.
<img width="1445" height="552" alt="image" src="https://github.com/user-attachments/assets/4be07881-70ff-4c36-bb22-f85d784a53b8" />

Étape 3 — Instrumentation dynamique avec Frida
J'ai écrit un script Frida qui cherche une instance vivante de MainActivity en mémoire et appelle manuellement la méthode Password().
<img width="1007" height="868" alt="image" src="https://github.com/user-attachments/assets/42fd0229-defd-427a-84bd-388b17f67be3" />
<img width="1918" height="908" alt="image" src="https://github.com/user-attachments/assets/50e73634-ad31-41c1-81ab-06feb710c84f" />

Le script affiche le mot de passe généré dans le terminal. Comme ce mot de passe change à chaque lancement, j'ai dû enchaîner rapidement avec l'étape suivante.

Étape 4 — Authentification Firebase et récupération du flag
J'ai écrit un script Python avec pyrebase4 qui utilise l'email et le mot de passe obtenus pour se connecter à Firebase, puis lit la base de données Realtime Database. La valeur retournée contenait le flag.
<img width="1553" height="793" alt="image" src="https://github.com/user-attachments/assets/6ac1a3f1-7d46-4a93-b874-eeff678f770d" />
<img width="1553" height="793" alt="image" src="https://github.com/user-attachments/assets/50c4f525-bba8-4b22-bc52-652d8c9910eb" />
Emulateur : 
<img width="543" height="888" alt="image" src="https://github.com/user-attachments/assets/361f3c1a-30d8-4df5-9bed-ededb8509fd6" />

Flag obtenu :

PWNSEC{C0ngr4ts_Th4t_w45_4N_345y_P4$$w0rd_t0_G3t!!!_0R_!5_!t???}
<img width="1026" height="167" alt="image" src="https://github.com/user-attachments/assets/d714d560-f7fe-4725-bf2f-bc3d7c577323" />
