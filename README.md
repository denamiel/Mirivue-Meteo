<p align="center"><img src="mirivue-meteo.svg" width="100" alt="Mirivue Météo"></p>

# Mirivue Météo

[🇫🇷 Français](#mirivue-météo) · [🇬🇧 English](#english) · [💬 Discussions et avis / Feedback](https://github.com/denamiel/Mirivue-Meteo/discussions)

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

## Captures d’écran / Screenshots

| Clair / Light | Sombre / Dark |
| --- | --- |
| [![Mirivue Météo, thème clair](captures/light-fr-daily.png)](captures/light-fr-daily.png) | [![Mirivue Météo, thème sombre](captures/dark-fr-daily.png)](captures/dark-fr-daily.png) |

Captures réelles du plasmoïde portable KDE Store 0.2.0, avec des données météo de démonstration. / Actual screenshots of the KDE Store widget, using sample forecast data.

### Les fonctionnalités

- Conditions actuelles, prévisions quotidiennes et horaires de MET Norway (met.no).
- Température, pression, humidité et vent.
- Durée du jour, horaires du soleil et icônes météo colorées.
- Apparence personnalisable, décimales au choix et effet verre dépoli.

Les éditions évoluent séparément ; leurs documentations précisent les fonctionnalités disponibles et les modalités d'installation. Le nom technique du paquet Fedora et l'identité Microsoft Store sont conservés pour permettre une mise à jour normale.

**Windows :** le code est public ; l’application reste provisoirement en test privé gratuit sur le Microsoft Store, accessible aux seuls comptes autorisés.

## Communauté, sources et contributions

- [**Discussions publiques : avis, questions et suggestions**](https://github.com/denamiel/Mirivue-Meteo/discussions), en français ou en anglais. Le [message d'accueil](https://github.com/denamiel/Mirivue-Meteo/discussions/1) est épinglé. Les commentaires de la [fiche KDE Store](https://store.kde.org/p/2385891/) restent également ouverts.

Le code et les licences de chaque édition se trouvent dans son dépôt. Prévisions : [MET Norway](https://www.met.no/en). Pour signaler une anomalie, utilise les issues de l'édition concernée et ne publie pas de données personnelles.

## English

**A simple, configurable desktop weather widget for KDE Plasma and Windows 11.**

- Current conditions and daily/hourly forecasts from [MET Norway](https://www.met.no/en).
- Temperature, pressure, humidity, wind, daylight duration and sunrise/sunset.
- Configurable display options, decimal temperatures and a frosted-glass effect.

The [KDE Store edition 0.2.0](https://store.kde.org/p/2385891/) is free for non-commercial use and does not require a custom native C++ module. It was qualified in Fedora 45 and Arch Linux (Plasma 6.8.4) and Ubuntu 26.04 (Plasma 6.6.7) test environments. Configure a precise location manually, or search for a place using Open-Meteo on demand. The [signed Fedora COPR edition](https://copr.fedorainfracloud.org/coprs/pdenams/Meteo-KDE/) is also available. A user-installed Store widget takes precedence over the RPM edition with the same ID; existing settings should be preserved.

The Windows Store distribution is currently restricted to private testers; source code is public. A new free public release is undergoing Microsoft certification. Public availability will be announced after it is verified.

### Join the community

- [**GitHub Discussions**](https://github.com/denamiel/Mirivue-Meteo/discussions): questions, feedback and suggestions in English or French.
- [KDE Store comments](https://store.kde.org/p/2385891/).
- Please report reproducible bugs to the [KDE](https://github.com/denamiel/Meteo-KDE/issues) or [Windows](https://github.com/denamiel/Mirivue-Meteo-Windows/issues) issue tracker, without personal data or precise location.
