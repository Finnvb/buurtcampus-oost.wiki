Aan de bouwfase heb ik de meeste tijd besteed tijdens de stage. Omdat plantswap al prototypes had van eerstejaarsstudenten en een styleguide heb ik minder tijd besteed aan de ontwerpfase en kon ik eerder beginnen met bouwen.

<b>Tech-stack</b>
* React
* NextJS
* Hygraph

Ik heb besloten om dit project te gaan maken met React en NextJS. Omdat er veel vraag is naar React developers leek het mij een goed idee om te oefenen door dit project te maken met deze frameworks.

React is een populaire UI-library ontwikkeld door Meta(Facebook) waarmee je gemakkelijke en snel interactieve webapps kunt bouwen. Gemakkelijk omdat je components kunt maken. Dit zijn herbruikbare stukjes code die ervoor zorgen dat je project leesbaar en onderhoudbaar blijft. En snel omdat je gebruik maakt van een virtual DOM. De virtual DOM is een kopie van de echte DOM verpakt in een JavaScript-object. Wanneer de DOM verandert, verandert de virtual DOM ook.
Bij het opnieuw renderen van de UI berekent de VDOM minmale DOM-bewerkingen. Dit zorgt voor een betere performance.

NextJS is een light framework dat bovenop React is gebouwd door Vercel en dat het gemakkelijk maakt om snelle, server-rendered websites te bouwen. NextJS heeft support voor SSR (Server Side Rendering) en SSG(Static Site Generation). Beide zorgen voor een betere performance van je webapplicatie. Ook heeft NextJS automatic Code Splitting wat ook bijdraagt aan de performance. In NextJS is routing gemakkelijk toe te passen door gewoon een nieuw mapje aan te maken in pages.

Hygraph is een headless contentmanagementsysteem waarmee je API's kunt bouwen. Het wordt gebruikt om content te creëren voor webapplicaties. Je gebruikt GraphQL om queries te schrijven. Met deze queries kun je specifieker aangeven wat voor data je precies wilt fetchen van hygraph.

## Code voorbeelden
Hieronder een aantal code snippets met uitleg:

```
import HamburgerMenuNav from "./HamburgerMenuNav";
import { Squash as Hamburger } from "hamburger-react";
import { useState } from "react";
function HamburgerMenu() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <nav className={classes.mobileNav}>
        <div
          className={classes.container}
          onClick={() => {
            setOpen(!open);
          }}
        >
          <Hamburger size={40} color="#FFFFFF" rounded />
        </div>

        {open && <HamburgerMenuNav />}
      </nav>
    </>
  );
}

export default HamburgerMenu;
```

Als eerste importeer ik de hamburgerMenuNav component, een hamburger animatie van hamburger-react en useState van React. UseState is een React Hook waarmee je de state kunt bepalen van een component. Ik maak een const variabele aan genaamd open met een initiële waarde van false. Zodra je op de div klikt met het Hamburger object wordt de setOpen() functie aangeroepen en wordt de waarde van open verandert naar true en wordt de hamburgeranimatie afgespeeld. En als open true is wordt de HamburgerMenuNav component weergegeven.


```
import { GraphQLClient, gql } from "graphql-request";
import NavBar from "components/NavBar";
import Footer from "components/Footer";
import classes from "../../styles/overviewpage.module.css";
import Link from "next/link";

function OverviewPage({ stekjes }) {
  return (
    <>
      <NavBar /> <h1 className={classes.header}>Alle stekjes</h1>
      <ul className={classes.plantContainer}>
        {stekjes.map((stekje, i) => (
          <li key={i}>
            <Link className={classes.link} href={`overview/${stekje.slug}`}>
              <div className={classes.plantItem}>
                <img
                  className={classes.plantImg}
                  src={stekje.fotos[0].url}
                  alt={stekje.fotos.url}
                />
                <p>{stekje.naam}</p>
              </div>
            </Link>
          </li>
        ))}
      </ul>
      <Footer />
    </>
  );
}

const graphcms = new GraphQLClient(
  "https://api-eu-central-1-shared-euc1-02.hygraph.com/v2/clbe0wlb32hx401ui0c2yfm49/master"
);

const QUERY = gql`
  query {
    stekjes {
      naam
      slug
      fotos {
        url
      }
    }
  }
`;

export async function getStaticProps() {
  const { stekjes } = await graphcms.request(QUERY);
  // console.log(stekjes);
  return {
    props: {
      stekjes,
    },
    revalidate: 30,
  };
}

export default OverviewPage;

```

Bovenin importeer ik componenten zoals de NavBar en de Footer, de graphQLClient object voor het fetchen van data van hygraph en CSS van de overviewpage module. Ik maak een const variabele, graphcms, met als waarde een nieuw GraphQLClient object en geef de endpoint URL mee om verbinding te maken met de API. Ook maak ik een const variabele genaamd QUERY met een GET query voor naam, slug en foto's van alle stekjes. 
In getStaticProps() wordt er een request gestuurd naar graphcms met als parameter QUERY. De waarde hiervan wordt in variabele stekjes gestopt. Vervolgens geef ik aan dat ik stekjes als prop wil gebruiken. Met getStaticProps() wordt de pagina statisch gegenereerd via de server (SSG). Met SSG wordt er één request gestuurd bij build time. Om ervoor te zorgen dat de gebruiker altijd de nieuwste content te zien krijgt gebruik ik de revalidate prop. Met de revalidate prop schakel ik ISG (Incremental Static Regeneration) in. Hiermee wordt er elke 30 seconden een nieuwe request gestuurd naar de server. Omdat ik stekjes als prop heb meegegeven kan ik met de map functie van elk stekje de naam, slug en foto genereren in HTML.

```
import nodemailer from "nodemailer";

const email = process.env.EMAIL;
const pass = process.env.EMAIL_PASS;

export const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: email,
    pass,
  },
});

export const mailOptions = {
  from: email,
  to: email,
};
```

```
import { mailOptions, transporter } from "config/nodemailer";

const handler = async (req, res) => {
  if (req.method === "POST") {
    const data = req.body;

    console.log(req.body);

    if (!data.naam || !data.email || !data.leeftijd || !data.workshop) {
      res.status(400).json({ message: "Bad request" });
    }

    try {
      await transporter.sendMail({
        ...mailOptions,
        subject: "Deelnemen workshop",
        text: "This is a test string",
        html: `<h1>${data.workshop}</h1><p>Naam:<br>${data.naam}</p><p>email:<br>${data.email}</p><p>leeftijd:<br>${data.leeftijd}</p><p>Workshop die ik wil volgen:<br>${data.workshop} </p>`,
      });
    } catch (error) {
      console.log(error);
      res.status(400).json({ message: error.message });
    }
  }

  res.status(200).json({ message: "form request sent" });
};

export default handler;
```
Bovenstaande code wordt uitgevoerd zodra je de op inschrijven klikt van een workshop. Met nodemailer zorg ik ervoor dat er een email wordt verstuurd naar een gmail adres. Als alle inputvelden van de form correct zijn ingevuld wordt er een template verstuurd met de gegevens van de gebruiker. Als dat niet zo is wordt er een error status verstuurd. 