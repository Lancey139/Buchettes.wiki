Lancer les commandes suivantes : 

python3 manage.py collectstatic
python3 manage.py migrate
python3 manage.py createsuperuser

Configurer l'email dans le settings.py
Se connecter en superuser et dans l'interface admin créer un groupe "Comite". Les utilisateurs membres du comité devront être ajouté à ce groupe.

En dev utiliser python manage.py runserver --noreload pour charger le serveur à cause du scheduler