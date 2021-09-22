# Besoins techniques

Il est nécessaire d’établir un moyen de communication audio entre le client et les techniciens en contact avec son potager.

Un service VoIP paraît idéal selon ces considérations.

# Identification et comparaison des solutions possibles

<details>
<summary><b>Solution A : Asterisk</b></summary>

> Asterisk is basically the gold standard when it comes to open source VoIP systems. It's an open source PBX platform that is used around the world by a variety of businesses of all sizes. In fact, many providers of cloud-based PBX solutions use Asterisk to power their service.

Asterisk est un autocommutateur téléphonique privé (PABX) pour les systèmes opératoires GNU/Linux.

Il s'agit du leader sur le marché des PBX VoIP open-source. Il fonctionne avec la plupart des téléphones et softphones compatibles avec SIP.

Il permet la messagerie vocale, les files d'attente, les agents d'appels, les musiques d'attente, etc. Il est possible d'ajouter l'utilisation des visioconférences par le biais de modules supplémentaires.

Son principal avantage est donc son énorme liste de features (qui continue à grandir d'année en année).

La plateforme Asterisk PBX est complètement gratuite et open-source, il est donc possible de la déployer et de la modifier selon les besoins, sans avoir à payer quoi que ce soit.

</details>

<details>
<summary><b>Solution B : Elastix/3CX Phone System</b></summary>

> This open source software package (Elastix) offers a complete unified communications solution, which includes an IP PBX, combined with fax, email, IM and collaboration functions. Elastix was originally based on the Asterisk platform and is used by many entrepreneurs who need a convenient and flexible communications solution for their new business. It's completely free to use, no matter the size of your business.

> 3CX is a business phone system that has received many positive comments from companies that use it, with many users praising how simple it is to operate. It offers features that let you work with both standard PSTN and VoIP phone systems. The whole platform is easy to set up and can run on a Windows server. This feature will be quite welcome for those who would rather avoid having to configure a Linux box just to deploy their own PBX.

Il semblerait que 3CX ait racheté Elastix en 2016, aussi je les grouperai dans la même catégorie.

3CX est un PBX basé sur la technologie SIP. Il permet d'effectuer des appels via la téléphonie publique (PSTN) ou via les services VoIP. Il permet également la visio-conférence.

3CX est compatible avec Windows, Linux et Raspberry Pi, mais n'est pas open-source.

Ce logiciel a l'avantage d'être facile à déployer et à administrer.

</details>

<details>
<summary><b>Solution C : SIPfoundry</b></summary>

> Since 2004, SIPfoundry has been one of the main competitors to the Asterisk open source PBX platform. In terms of features, it offers much of the same functionality that the Asterisk engine can deliver. You can customize SIPfoundry to create a communications system that is fully tailored to the needs of your business.

Il s'agit d'une organisation à but non lucratif qui développe des services téléphoniques open source basés sur la technologie SIP.

Avec SIPfoundry, il est possible de mettre en place un système basique d'appel, ou bien d'implémenter un système plus complexe. SIPfoundry supporte les communications par la voix ou la vidéo, la messagerie et possède un client mobile.

SIPfoundry est un PBX open-source a priori gratuit, mais l'équipe de développement propose aussi un support professionnel abordable pour des entreprises.

</details>

## Comparatif

| PBX | Asterisk | Elastix/3CX | SIPfoundry |
| --- | --- | --- | --- |
| OS | GNU/Linux | Linux | linux |
| Support | Documentation complète | Limitée | Limitée |
| Liscence | GPLv2 | Propriétaire | Propriétaire |
| Messagerie vocale | oui | oui | A priori, propose les mêmes fonctionnalités qu'Asterisk |
| Messagerie instantanée | oui | oui | A priori, propose les mêmes fonctionnalités qu'Asterisk |
| Visio-conférence | oui | oui | A priori, propose les mêmes fonctionnalités qu'Asterisk |
| Utilisation sur smartphone | oui | oui | oui |
| GUI | oui | oui | A priori, propose les mêmes fonctionnalités qu'Asterisk |
| SIP | oui | oui | oui |
| Pros | Gratuit, très bonne réputation (leader du marché), beaucoup de fonctionalités | Gratuit la première année (ensuite ça reste pas très cher: autour d'1€ par mois et par utilisateur), bonne documentation et très grosse communauté | Les mêmes fonctionalités qu'Asterisk |
| Cons | Assez ancien, faible évolutivité, difficile à maintenir sur une entreprise grandissante | Aide limitée | Les paquets de support professionnel sont payants |

## Choix, description précise et justification

# Elements à configurer

# Sources

1. Daxhelet N. GitHub [En ligne] ; 17 août 2021 [consulté le 22 septembre 2021]. Disponible : [github.com](https://github.com/nicodax/ADMIN_2TL1-7/wiki/Analyse-du-service-VoIP)