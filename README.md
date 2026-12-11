# 🧬 BioBanco

🇺🇸 English | 🇧🇷 [Português](README.pt-BR.md)

REST API and web app for requesting biological samples from a biobank.

Personal portfolio project from the Software Testing Mentorship Program led by Julio de Lima. The application was built to be tested (API testing, manual testing, and exploratory testing). That's why it is small, has clear business rules, and comes with ready-to-use test data.

## What this application is

A biobank stores biological samples (blood, DNA, microorganism cultures) and makes them available to researchers. In BioBanco, the researcher can:

- **Sign up:** create an account with name, institution, email, and password.
- **Log in:** sign in and receive a JWT token.
- **Request list:** build a list of the samples they want to receive, choosing the number of aliquots (portions of the sample, each one in its own tube) for each sample.
- **Request checkout:** choose how to pay the processing fee, enter the lab address, and confirm. The stock is updated and the request goes to the history.

## Adapting the assignment

The original assignment asked for an e-commerce app with Login, Sign Up, Cart, and Checkout. Since the goal was to build something different from the e-commerce app shown in class, the theme was adapted to biological sample request management, using the author's background in Biology. All features and business rules were kept, just renamed to fit the new context:

| Assignment (e-commerce) | BioBanco (sample management) |
| --- | --- |
| Product | Biological sample |
| Product stock | Available aliquots (sample tubes) |
| Cart | Request list |
| Checkout | Request checkout |
| Customer | Researcher |
| Cash payment with 10% discount | Fee paid via PIX with 10% discount |
| VIP customer (after R$ 300.00) with free shipping | Partner Researcher (after R$ 300.00) with free refrigerated transport |

> **PIX** is Brazil's instant payment system. Amounts are in Brazilian reais (R$).

**Tech stack:** Node.js, Express, in-memory MongoDB (mongodb-memory-server + Mongoose), JWT, Swagger UI, and plain HTML/CSS/JavaScript for the website.

Data is stored in memory only. Every time the application restarts, the database goes back to its initial state with the test data below.

## How to install

Requirements: Node.js 18 or higher and npm.

```bash
git clone <repository-url>
cd biobanco
npm install
```

On the first run, mongodb-memory-server downloads a MongoDB binary (about 100 MB). This happens only once and needs an internet connection.

## How to run

```bash
npm start
```

For development, with automatic restart when files are saved:

```bash
npm run dev
```

The default port is 3000. To use a different port:

```bash
PORT=4000 npm start
```

Optional environment variables:

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3000` | Server port |
| `JWT_SECRET` | `biobanco-segredo-de-desenvolvimento` | JWT signing key |

The JWT token expires after 2 hours.

## Included test data

### Researchers (password for all: `123456`)

| Name | Email | Institution (fictional) | Partner | Total spent | Use it to test |
| --- | --- | --- | --- | --- | --- |
| Ana Souza | ana.souza@biobanco.test | Universidade Federal do Vale Verde | Yes | R$ 350.00 | Free transport (rule 3) |
| Bruno Lima | bruno.lima@biobanco.test | Instituto de Pesquisa Aurora | No | R$ 0.00 | Regular researcher, pays transport |
| Carla Mendes | carla.mendes@biobanco.test | Centro de Biociências Horizonte | No | R$ 250.00 | R$ 50.00 away from becoming a Partner |

All names, institutions, and emails are fictional. The emails use the `.test` domain, which is reserved for testing and doesn't belong to anyone.

### Samples

| Code | Sample | Type | Storage | Fee per aliquot | Available aliquots |
| --- | --- | --- | --- | --- | --- |
| BIO-001 | Human whole blood (EDTA) | Blood | -80 °C | R$ 80.00 | 10 |
| BIO-002 | *Arabidopsis thaliana* genomic DNA | DNA | -20 °C | R$ 120.00 | 5 |
| BIO-003 | *Escherichia coli* K-12 culture | Bacterial culture | -80 °C | R$ 60.00 | 0 (out of stock) |
| BIO-004 | Human serum | Serum | -80 °C | R$ 70.00 | 8 |
| BIO-005 | Zebrafish (*Danio rerio*) total RNA | RNA | -80 °C | R$ 150.00 | 1 (last one) |
| BIO-006 | Yeast culture S288C (*Saccharomyces cerevisiae*) | Yeast culture | -80 °C | R$ 50.00 | 12 |

BIO-003 is used to test an out-of-stock sample, and BIO-005 to test the stock limit (only 1 aliquot). Sample ids are generated on every run. Call `GET /api/amostras` to get the current ids.

## Business rules

| # | Rule | Details |
| --- | --- | --- |
| 1 | 10% discount with PIX | If the processing fee is paid via `pix`, the researcher gets a 10% discount on the samples subtotal. The discount does not apply to transport. Accepted payment methods: `pix`, `cartao` (card), `boleto` (bank slip). |
| 2 | Only samples in stock can be added | Samples with no available aliquots cannot be added to the list. The total quantity of a sample in the list cannot exceed the stock either. At checkout, the stock is checked again, because it may have changed. |
| 3 | Free transport for Partners only | Refrigerated transport costs R$ 45.00 per request. Partner Researchers don't pay for transport. A researcher becomes a Partner when the total paid in fees (subtotal minus discount, without transport) reaches R$ 300.00. The benefit starts on the next request. |

### How the total is calculated

```
subtotal  = sum of (sample fee × quantity)
discount  = 10% of subtotal if payment is PIX; otherwise 0
transport = 0 if the researcher is already a Partner; otherwise R$ 45.00
total     = subtotal - discount + transport
```

**Example with Carla** (R$ 250.00 accumulated, not a Partner), requesting 1 aliquot of BIO-001 via PIX: subtotal R$ 80.00, discount R$ 8.00, transport R$ 45.00, total R$ 117.00. She now has R$ 322.00 accumulated and becomes a Partner, so her next request has free transport.

## Main response codes

| Code | When it happens |
| --- | --- |
| 400 | Missing required field, invalid format, invalid payment method, empty list |
| 401 | No token, invalid/expired token, or login with wrong credentials |
| 404 | Sample or request not found |
| 409 | Sign up with an email that already exists |
| 422 | Rule 2 violated: sample out of stock or quantity greater than available |

## Important URLs

With the application running on the default port:

| What | URL |
| --- | --- |
| Website | http://localhost:3000 |
| Swagger UI (interactive docs) | http://localhost:3000/api-docs |
| API spec in YAML | http://localhost:3000/swagger.yaml |
| REST API base | http://localhost:3000/api |
| Health check | http://localhost:3000/api/health |

## API endpoints

| Method | Route | Auth | Description |
| --- | --- | --- | --- |
| POST | `/api/auth/cadastro` | No | Sign up a researcher |
| POST | `/api/auth/login` | No | Log in (returns the token) |
| GET | `/api/amostras` | No | Sample catalog |
| GET | `/api/amostras/{id}` | No | Sample details |
| GET | `/api/lista` | Yes | View the request list |
| GET | `/api/lista/resumo?formaPagamento=pix` | Yes | Preview of subtotal, discount, transport, and total |
| POST | `/api/lista/itens` | Yes | Add a sample to the list |
| DELETE | `/api/lista/itens/{amostraId}` | Yes | Remove a sample from the list |
| DELETE | `/api/lista` | Yes | Empty the list |
| POST | `/api/solicitacoes` | Yes | Check out the request |
| GET | `/api/solicitacoes` | Yes | Request history |
| GET | `/api/solicitacoes/{id}` | Yes | Request details |
| GET | `/api/pesquisadores/me` | Yes | Logged-in researcher profile |

For authenticated routes, send the header `Authorization: Bearer <token>`. In Swagger UI, click **Authorize** and paste only the token.

> The API routes and field names are in Portuguese, as in the original project.

## Project structure

```
biobanco/
├── docs/swagger.yaml      # OpenAPI specification
├── public/                # Website (HTML, CSS, JS)
└── src/
    ├── server.js          # Starts the in-memory database, seeds it, and starts the server
    ├── app.js             # Express, routes, Swagger, and error handling
    ├── db.js              # Connection to mongodb-memory-server
    ├── seed.js            # Test data
    ├── middlewares/       # JWT authentication
    ├── models/            # Researcher, Sample, Request
    ├── routes/            # API routes
    └── services/regras.js # Business rules
```

The website has light and dark mode (toggle in the top right corner), and the choice is saved in the browser.

Website elements have `data-testid` attributes to make them easy to find in tests.

## Testing

All the testing work is in the [`testes`](testes/) folder (in Portuguese):

| Test type | Amount | Result |
| --- | --- | --- |
| Accessibility | 14 (ACE) | 4 bugs found |
| Test cases | 16 (CT) | 16 passed |
| Exploratory sessions (SBTM) | 3 (EXP) | 4 bugs found |
| Manual API tests (Swagger) | 12 (API) | 11 passed, 1 failed (confirmed a bug) |
| Performance (k6) | 3 (PERF) | Approved with 10 users; login above the limit with 20 users (risk logged) |
| API automation (Mocha, Chai, Supertest) | 5 | 5 passed |
| Web automation (Cypress) | 3 | 3 passed |

The folder also includes the test plan, 9 documented bugs (BUG-01 to BUG-09) with severity and priority, and screenshots as evidence.
