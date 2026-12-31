<p align="center"><img src="mirivue-meteo.svg" width="100" alt="Mirivue Météo"></p>

# Mirivue Météo

Un widget météo de bureau simple, lisible et configurable pour **KDE Plasma** et **Windows 11**. Les deux éditions partagent le même esprit : les informations essentielles au premier coup d'œil, sans compte dans l'application.

## Choisir son édition

| KDE Plasma | Windows 11 |
| --- | --- |
| [**Mirivue Météo pour KDE**](https://github.com/denamiel/Meteo-KDE) | [**Mirivue Météo pour Windows**](https://github.com/denamiel/Mirivue-Meteo-Windows) |
| Plasmoïde natif Plasma 6 | Application de bureau native WPF |
| [**KDE Store – widget portable 0.2.0**](https://store.kde.org/p/2385891/) | Gratuit, test privé |
| [Paquets Fedora signés sur COPR](https://copr.fedorainfracloud.org/coprs/pdenams/Meteo-KDE/) | [Microsoft Store – test privé](https://apps.microsoft.com/detail/restricted/9N2ZGF58G5LD) |
| [Documentation et installation](https://github.com/denamiel/Meteo-KDE#readme) | [Documentation et installation](https://github.com/denamiel/Mirivue-Meteo-Windows#readme) |

**KDE Plasma :** la version portable du KDE Store est gratuite pour un usage non commercial et ne requiert aucun module C++ externe spécifique. Elle a été qualifiée sur Fedora 45 et Arch Linux (Plasma 6.8.4), ainsi que sur Ubuntu 26.04 (Plasma 6.6.7), dans des environnements de test. L'édition RPM Fedora demeure disponible. Une installation utilisateur du Store masque l'édition RPM de même identifiant : si tu utilises déjà le RPM, ne supprime pas tes widgets ni leurs réglages. Le retour arrière en conservant le RPM a été testé. Voir la [fiche KDE Store](https://store.kde.org/p/2385891/) et le [code exact de la version portable](https://github.com/denamiel/Meteo-KDE/tree/2093c8f08dadea9bdc9da08d0c61bba6e3ac61ed).

### Les fonctionnalités

- Conditions actuelles, prévisions quotidiennes et horaires de MET Norway (met.no).
- Température, pression, humidité et vent.
- Durée du jour, horaires du soleil et icônes météo colorées.
- Apparence personnalisable, décimales au choix et effet verre dépoli.

Les éditions évoluent séparément ; leurs documentations précisent les fonctionnalités disponibles et les modalités d'installation. Le nom technique du paquet Fedora et l'identité Microsoft Store sont conservés pour permettre une mise à jour normale.

**Windows :** le code est public ; l’application reste provisoirement en test privé gratuit sur le Microsoft Store, accessible aux seuls comptes autorisés.

## Sources et contributions

Le code et les licences de chaque édition se trouvent dans son dépôt. Prévisions : [MET Norway](https://www.met.no/en). Pour signaler une anomalie, utilise les issues de l'édition concernée et ne publie pas de données personnelles.

## English

Mirivue Météo is a simple, configurable desktop weather widget for KDE Plasma and Windows 11. Choose your platform above for source code, documentation and installation. The [KDE Store edition](https://store.kde.org/p/2385891/) is available free for non-commercial use and does not require a custom native module. The Windows Store distribution is currently restricted to private testers; source code is public.
