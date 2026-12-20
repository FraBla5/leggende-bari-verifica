# Leggende di Bari · Verifica delle carte

Pagina pubblica che controlla se una carta del gioco «Leggende di Bari» è autentica.

Il QR sul retro di ogni carta apre questa pagina con il codice e la firma della carta. La pagina chiede al server del gioco se la firma è giusta e, se lo è, mostra solo i dati pubblici della carta: spiritello, numero, DNA, giorno della cattura e nome di gioco dello scopritore. Mai il luogo, l'ora o l'account di chi la possiede.

La pagina non contiene segreti: l'indirizzo del server e la chiave pubblicabile sono pubblici per natura. La firma si calcola solo sul server.

Pagina: https://frabla5.github.io/leggende-bari-verifica/

Il testo della pagina nasce nel progetto del gioco (`verifica/modello.html`, preparato con `npm run pagina-verifica`): le modifiche si fanno lì e poi si copiano qui.
