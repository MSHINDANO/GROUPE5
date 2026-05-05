# GROUPE5
Les 3 rapports. 

# GROUPE 5 - Travaux Pratiques

## TP1 - Tor Routing Service
Anonymisation par réseau oignon (3 couches de chiffrement)
- Changement d'IP toutes les 5 secondes
- Signal NEWNYM via API Tor

## TP2 - Proxy HTTP Intercepteur
Proxy sur le port 8888
- Blocage de domaines (blocklist)
- Logs formatés [HH:MM:SS]
- Statistiques temps réel (req/s, KB/s)

## TP3 - Scanner Réseau Multi-fonctions
Scan de ports multi-threadé
- Banner grabbing
- Détection OS par TTL (64=Linux, 128=Windows)
- Rapport HTML généré

## Auteurs
Groupe 5 -
Kinkeni Ambu Djoulia 
Fatuma mutindo Ashley 
Kamakumbi Aziza Catherine
Paul lungela paul 
Odimba okitondo Jonathan
## Exécution

```bash
# TP1
sudo python3 tp1_tor_complet.py

# TP2
python3 proxy_intercepteur.py

# TP3
python3 network_scanner_v2.py 127.0.0.1
