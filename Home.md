Deze Wiki beschrijft de solution architectuur voor de door Atos ontwikkelde Common Ground componenten voor Zaakgericht Werken.

[Huidige solution architecture](https://github.com/NL-AMS-LOCGOV/solution-architecture/blob/main/Melding%20Klein%20Evenement%202022-02-01.jpg)

Na het invullen van een formulier in Open Formulieren wordt:
1. De inhoud van het formulier in gestructureerd formaat (JSON) opgeslagen als ProductAanvraag in Open registraties
2. Het formulier in PDF formaat opgeslagen als document in Open Zaak

Het aanmaken van de ProductAanvraag in Overige registraties zorgt er voor dat er een notificatie wordt gestuurd naar Open Notificaties. Het Zaakafhandel component heeft een abonnement op notificaties waardoor Open Notificaties de notificatie weer door stuurt naar het Zaakafhandel component. Na het ontvangen van de notificatie van het aanmaken van een nieuwe ProductAanvraag in Overige registraties maakt het Zaakafhandel component een nieuwe zaak aan. Deze zaak wordt gekoppeld aan zowel de ProductAanvraag in Overige registraties als aan het PDF document in Open Zaak. Bovendien wordt er een CMMN Case gestart voor de zaak. Het zaaktype van de nieuwe zaak wordt door het Zaakafhandel component bepaald en wordt afgeleid van het ingevulde formulier. De gestarte CMMN Case wordt weer afgeleid van het zaaktype en kan worden geconfigureerd in het Zaakafhandel component middels zaak behandel parameters.