# Gestionale per un negozio di computer

Applicazione desktop in Java Swing, scritta per un esame universitario. È la prima versione di [Gestisco.IO](https://github.com/AimDefix03/gestisco-io), il gestionale web che ne ha preso il posto.

![La lista dei prodotti](https://giovanni-de-filippo.vercel.app/img/desktop/08-lista-prodotti.webp)

Un video e le altre schermate sono nella [pagina del progetto](https://giovanni-de-filippo.vercel.app/progetti/gestionale-desktop).

## Cosa fa

- Accesso e registrazione, con ruoli Admin e Cliente
- Inserimento e lista dei prodotti
- Carrello e acquisto simulato in contanti, con carta o bancomat
- Servizi extra sui prodotti: assemblaggio, garanzia estesa e manutenzione

## Pattern usati

| Pattern | Dove | A cosa serve |
|---|---|---|
| Factory | `factory` | Creare prodotti hardware e software |
| Strategy | `strategy` | Cambiare metodo di pagamento senza toccare il carrello |
| Command | `command` | Aggiungere un prodotto al carrello |
| Decorator | `decorator` | Aggiungere servizi extra senza modificare il prodotto |

## Avvio

Servono Java 17 e Maven.

```bash
mvn package
java -jar target/gestionale-negozio-computer-1.0.0.jar
```

I test si lanciano con `mvn test`.

## Limiti

I dati sono salvati in file `.dat` sul computer, password comprese e in chiaro. Va bene per un esame, non per un negozio vero. Gestisco.IO usa PostgreSQL.
