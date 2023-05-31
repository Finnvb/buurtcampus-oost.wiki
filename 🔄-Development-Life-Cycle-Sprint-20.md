# 🔎 Analyseren
In sprint 20 heb ik voor mijn individuele opdracht verder gewerkt aan Plantswap. Ik heb gekeken welke issues nog openstaan waar ik aan kan gaan werken deze sprint. Deze issues heb ik gerangschikt op prioriteit volgens de Moscow-principe zodat ik weet welke issues meer van belang zijn en welke minder. Vervolgens heb ik deze issues toegevoegd aan het project board.
 Ook heb ik een aantal nieuwe issues toegevoegd zoals een account kunnen aanmaken en in kunnen loggen en het  toevoegen van een dark mode. Omdat ik dit nog niet eerder had gedaan en het mij een uitdaging leek.
# 🎨 Ontwerpen
Voor mijn individuele opdracht heb ik geen nieuwe ontwerp gemaakt omdat dat niet echt nodig was. Na de analysefase ben ik gelijk de bouwfase ingegaan. Voor mijn teamopdracht, Shoesight, ben ik veel meer bezig geweest met schetsen en ontwerpen omdat dat project nog in de beginfase zit. De opdrachtgever had namelijk nog geen goed beeld van hoe de website er uit moet komen te zien. 

# 🔨 Bouwen

## account aanmaken/inloggen

Onderstaande code is een component dat ervoor zorgt dat je met een formulier in kan loggen en/of een account kan aanmaken met authenticatie. 
Als eerste worden de benodigde dependencies geïmporteerd van React en Next en wordt er een CSS module geïmporteerd voor de styling.
    De functie createUser is een asynchrone functie die een POST request stuurt naar endpoint "/api/auth/signup" met de opgegeven e-mail en password. Het verwacht een JSON response en gooit een foutmelding als de response niet succesvol is. 
In AuthForm worden een aantal const variabelen aangemaakt: isLogin, router, emailInputRef, passwordInputRef. isLogin is een boolean waarde die kijkt of de gebruiker in de inlogmodus zit (true) of de signinmodus (false). Router is een variabele die de instance van Next.js-router opslaat. En als laatste worden twee variabelen aangemaakt die gebruik maken van useRef en zo toegang krijgen tot de waardes die zijn ingevoerd in de inputvelden.
switchAuthModeHandler is een callback functie die de isLogin variabele verandert als de gebruiker op "Create new account" of "Login with existing account" klikt.
De functie submitHandler is een asynchrone functie die het formulierinzending behandelt wanneer de gebruiker op de knop "Login" of "Create Account" klikt. Met “event.preventDefault()” wordt er voorkomen dat de pagina wordt ververst. Vervolgens worden de waarden opgehaald die door de gebruiker zijn ingevoerd in de inputvelden.
Als isLogin true is (inlogmodus), roept het de signIn-functie aan uit de "next-auth/react" library met de "credentials" provider en de ingevoerde email en password. Als er geen foutmelding is, wordt de gebruiker doorgestuurd naar de homepage met behulp van router.replace("/").
Als isLogin false is (aanmeldingsmodus), probeert het een nieuwe gebruiker aan te maken door de createUser functie aan te roepen. Het wacht op het resultaat en geeft in de console aan of het succesvol was of niet.

```
import { useState, useRef } from "react";
import classes from "./auth-form.module.css";

import { signIn } from "next-auth/react";
import { useRouter } from "next/router";

async function createUser(email, password) {
  const response = await fetch("/api/auth/signup", {
    method: "POST",
    body: JSON.stringify({ email, password }),
    headers: {
      "Content-Type": "application/json",
    },
  });

  const data = await response.json();

  if (!response.ok) {
    throw new Error(data.message || "Something went wrong");
  }

  return data;
}

function AuthForm() {
  const emailInputRef = useRef();
  const passwordInputRef = useRef();
  const [isLogin, setIsLogin] = useState(true);
  const router = useRouter();
  function switchAuthModeHandler() {
    setIsLogin((prevState) => !prevState);
  }

  async function submitHandler(event) {
    event.preventDefault();

    const enteredEmail = emailInputRef.current.value;
    const enteredPassword = passwordInputRef.current.value;
    if (isLogin) {
      const result = await signIn("credentials", {
        redirect: false,
        email: enteredEmail,
        password: enteredPassword,
      });

      if (!result.error) {
        router.replace("/");
      }

      console.log(result);
    } else {
      try {
        const result = await createUser(enteredEmail, enteredPassword);
        console.log(result);
      } catch (error) {
        console.log(error);
      }
    }
  }
```


# 🗿 Integreren
Voor het integreren van dit project heb ik weer gebruik gemaakt van [Vercel](https://vercel.com/). Vercel is snel om op te zetten en gemakkelijk om te gebruiken. Om MongoDB te kunnen gebruiken voor het opslaan van users moest ik een nieuwe environment variable toevoegen. Deze variable bevat de URL van de database waar verbinding mee wordt gemaakt.

[Live versie](https://buurtcampus-oost.vercel.app/)
# ♨️ Testen