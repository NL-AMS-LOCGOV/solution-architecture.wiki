Deze Wiki beschrijft de solution architectuur voor de door Atos ontwikkelde Common Ground componenten voor Zaakgericht Werken.

[Huidige solution architecture](https://github.com/NL-AMS-LOCGOV/solution-architecture/blob/main/Melding%20Klein%20Evenement%202022-02-01.jpg)

Na het invullen van een formulier in _Open Formulieren_ wordt:
1. De inhoud van het formulier gestructureerd (JSON) opgeslagen als _ProductAanvraag_ in _Open registraties_
2. Het formulier in PDF formaat opgeslagen als document in _Open Zaak_

Het aanmaken van de _ProductAanvraag_ in _Overige registraties_ zorgt er voor dat er een notificatie wordt gestuurd naar _Open Notificaties_. Het _Zaakafhandel_ component heeft een abonnement op notificaties waardoor _Open Notificaties_ de notificatie weer door stuurt naar het _Zaakafhandel_ component. Na het ontvangen van de notificatie van het aanmaken van een nieuwe _ProductAanvraag_ in _Overige registratie_s maakt het _Zaakafhandel_ component eem nieuwe zaak aan. Deze zaak wordt gekoppeld aan de _ProductAanvraag_ in _Overige registraties_ en aan het PDF document in _Open Zaak_.  