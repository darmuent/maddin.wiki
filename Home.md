from django import forms

class PollForm(forms.ModelForm):
    class Meta:
        model = Poll

def edit(request, poll_id):
    pass #...


Ist dieses Model aus (user, organisational_unit, application, role_in_application) richtig für meine zukünftige Benutzerverwaltung?

from django.db import models

class user(models.Model):
    uxxxs = models.CharField(max_length=7)       # aus ldap/ad
    oe = models.ManyToManyField(oe)                  # 1 Nutzer kann für mehrere Einrichtungen arbeiten
    role = models.ManyToManyField(role)             # Jeder Nutzer hat mehrere Rollen in mehreren EDV-Systemen

class app(models.Model):
    name = models.CharField(max_length=7)       # SAP, ChreMaSoft
    responsible = models.ForeignKey(user)           # Systemverantwortlicher/Admin
   
class role(models.model)
                name= models.CharField(max_length=20)          # Ambulanz, Admin
                app= models.ForeignKey(app)                                  # System, zu dem die Rolle gehört: Chremasoft.Admin <> SAP.Admin

class oe(models.Model):
    shortname = models.CharField(max_length=8)            # UAK

# Ich lasse mal den Rest weg

Jetzt möchte ich 4 Einzelmasken haben für die einzelnen Tabellen und 3, um die Zuordnung von
-	Nutzer zu oe, 
-	Nutzer zu Rolle und 
-	Rolle zu App
zu editieren wie bei django-admin die Nutzer und Gruppen.

