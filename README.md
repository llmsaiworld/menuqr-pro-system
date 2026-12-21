# MenuQR Pro — Système restaurant complet (white-label)

Menu QR client + commande WhatsApp, tables/QR par table, cuisine temps réel (statuts),
livraison (zones, frais, livreurs), stock ingrédients + alertes, personnel + pointage,
caisse jour/mois, statistiques graphiques, admin (nom, logo, couleurs, menu, prix).
Arabe RTL + Français, mobile/desktop, données démo marocaines réalistes.

Sécurité : PIN personnel (hash SHA-256), échappement XSS partout, import JSON validé
(≤1 Mo, prix bornés, catégories fermées), upload logo png/jpg/webp ≤500 Ko redimensionné,
panier borné 0–99, CSP + referrer no-referrer.

Limite honnête démo : localStorage (un seul appareil). Version vendue : compte privé +
base de données pour synchroniser clients/cuisine/livraison en temps réel multi-appareils.
Domaine non inclus. Aucune information personnelle, marque générique « Restaurant Atlas »
à personnaliser par le client.
