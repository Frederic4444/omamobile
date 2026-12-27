<!-- SPDX-License-Identifier: MIT -->
# Orange France carrier settings (MCC/MNC 208/01)

Untested on hardware. Values below come from public sources only.
Nothing here was checked on an Orange SIM or on this phone.

The default dodge NetworkManager profile stays APN `internet`. These
files are optional and are not installed by `device/dodge/modem/install`.

IMS settings for Orange France wait on open pull request #1529, which
adds `imsd`. They are not in this change.

## Identity

| Field | Value | Source |
| --- | --- | --- |
| MCC | 208 | Orange assistance, Samsung Android 14 APN check (updated 2026-02-17) |
| MNC | 01 | same |
| Operator | Orange France | same |

https://assistance.orange.fr/article/comment-verifier-le-parametrage-internet-et-d-envoi-des-mms-sur-votre-mobile-samsung-sous-android-14_965272

## Data and MMS (Orange World)

| Field | Value | Source |
| --- | --- | --- |
| APN | `orange` | Orange assistance, Samsung Android 14 and Android 15 pages |
| Username | `orange` | same |
| Password | `orange` | same |
| Authentication | PAP | same |
| APN protocol | IPv6 | same |
| Roaming protocol | IPv4v6 | same |
| APN type | `default,dun,supl,mms,xcap` | same |
| MMSC | `http://mms.orange.fr` | same |

Android 15 tutorial with the same fields:
https://assistance.orange.fr/univers-mobile/configurer/samsung-galaxy-s21-5g/verifier-les-parametres-internet-ou-mms-orange

Config files:

- `device/dodge/modem/orange-fr-cellular.nmconnection`
- `device/dodge/modem/mms-orange-fr.conf`

GNOME `mobile-broadband-provider-info` lists contract APN `orange.fr`
and a separate MMS APN `orange-acte`. Those values are not written into
the optional profile.

TODO: confirm on an Orange SIM whether the live network wants APN
`orange` or `orange.fr`.
