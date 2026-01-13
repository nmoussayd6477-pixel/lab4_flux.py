# lab4_flux.py
# Sujet : Structures de contrôle (if, while, for)


def executer_labo():
    seuil = 10
    notes = []
    max_notes = 10  # Limite de sécurité
    
    print(f"--- Saisie des notes (Seuil d'admission : {seuil}) ---")
    print("Tapez 'stop' pour terminer ou entrez jusqu'à 10 notes.\n")

    # 1. BOUCLE DE SAISIE (WHILE)
    while len(notes) < max_notes:
        entree = input(f"Note {len(notes) + 1} : ").strip()
        
        # Vérification du mot-clé de sortie
        if entree.lower() == "stop":
            break
            
        # Gestion des erreurs de saisie
        try:
            note = float(entree)
            
            # Validation de la plage de note
            if note < 0 or note > 20:
                print("Erreur : La note doit être entre 0 et 20.")
                continue  # Recommence l'itération sans ajouter la note
                
            notes.append(note)
            
        except ValueError:
            print("Saisie invalide : Veuillez entrer un nombre ou 'stop'.")
            continue

    # 2. TRAITEMENT ET AFFICHAGE (FOR + ENUMERATE)
    print("\n--- Résultats des étudiants ---")
    if not notes:
        print("Aucune note n'a été saisie.")
    else:
        for index, note in enumerate(notes, start=1):
            # Utilisation de l'opérateur ternaire pour le statut
            statut = "Admis" if note >= seuil else "Refusé"
            
            # Détermination de la mention (elif)
            if note >= 16:
                mention = "Très Bien"
            elif note >= 12:
                mention = "Bien"
            else:
                mention = "Passable" if note >= 10 else "N/A"
            
            print(f"Étudiant {index} : Note {note:05.2f}/20 → {statut} ({mention})")

        # 3. CALCUL DE LA MOYENNE (BILAN GLOBAL)
        moyenne = sum(notes) / len(notes)
        print("-" * 30)
        print(f"Moyenne de la classe : {moyenne:.2f}/20")
        print("Félicitations à tous !" if moyenne >= seuil else "Des efforts sont attendus.")

if __name__ == "__main__":
    executer_labo()