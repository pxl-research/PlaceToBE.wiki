# AS-IS (NSIV)
Enkel onderwijs

Schoolspecifiek datamodel

Vaste filters zoals leerjaar, richting

Beheer door vaste admins

# TO-BE (GVPP)
Meerdere sectoren (onderwijs, zorg, recreatie…)

Generiek datamodel (organisatie, locatie, capaciteit)

Dynamisch filtermodel (per sector configureerbaar): Er zijn 4 basistypes van filters (enum, date, int, geo). Elke filter is afgeleid van deze en heeft zijn eigen attributen. Zo kan er ook een herbruikbaar UI-element gemaakt worden.

Admins beheren per organisatie

# Migratie-aanpak:
Bouw GVPP volledig los van NSIV

Hergebruik elementen uit NSIV