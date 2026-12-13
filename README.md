# EcoLoop AI ♻️

### Turn Waste into Worth. Build a Sustainable Future.

EcoLoop AI is an AI-powered waste-management and recycling platform
designed to help individuals, households, and students make more
informed decisions about waste identification, segregation, recycling,
reuse, and responsible disposal.

The platform combines AI-powered image analysis, recycling guidance,
creative upcycling concepts, and cloud-based services to make
environmental action more accessible and engaging.

**Project focus:** Artificial Intelligence · Environmental
Sustainability · Waste Management · Recycling · Circular Economy
https://main.ddhuqyuxk2047.amplifyapp.com/
------------------------------------------------------------------------

## 🌍 Problem

Improper waste disposal, limited awareness of waste segregation, and
uncertainty about recycling and safe disposal make it difficult for
people to manage everyday waste responsibly. EcoLoop AI aims to make
useful guidance easier to access by helping users identify waste and
explore practical next steps.

## 💡 Solution

Users can submit a waste image for AI analysis, explore recycling
information, ask questions through an AI assistant, and generate visual
upcycling concepts.

**Identify → Understand → Reuse or Recycle → Take Action → Track
Progress**

------------------------------------------------------------------------

## ✨ Features

### Core application capabilities

-   **AI Waste Image Analysis:** Upload a waste image and receive
    AI-generated identification, material information, observations,
    recommendations, and relevant safety guidance.
-   **Recycling Guidance:** Explore guidance for plastic, paper, glass,
    metal, organic waste, electronic waste, and textiles.
-   **AI Upcycling Artwork:** Generate a visual concept showing how a
    suitable discarded item could be creatively reused.
-   **EcoLoop AI Assistant:** Ask questions about waste management,
    recycling, reuse, and sustainability.
-   **Recycling and Environmental Actions:** Explore actions and
    guidance intended to encourage responsible waste practices.
-   **Impact-oriented experience:** The application includes an
    environmental activity and impact-tracking direction to help users
    understand their recorded actions.

### Planned / expandable capabilities

The following are proposed areas for continued development. Their
availability depends on the current deployed build and data
integrations:

-   Household waste-planning checklists and weekly goals.
-   Student sustainability challenges and activity rewards.
-   Expanded waste-reduction calculator with transparent assumptions.
-   Verified recycling-centre discovery by material and location.
-   More detailed, locally relevant recycling instructions.

------------------------------------------------------------------------

## 🧠 How It Works

1.  **Upload or search:** Submit a picture of a waste item or explore
    waste information.
2.  **AI analysis:** The backend validates the image and sends supported
    image content to the AI vision service.
3.  **Get recommendations:** Review the identified item, material,
    observations, recommendations, and safety information.
4.  **Explore reuse:** Generate an AI artwork concept for suitable
    upcycling ideas.
5.  **Learn and act:** Use recycling guidance and the assistant to
    explore responsible next steps.

AI-generated recommendations are informational. Actual recycling
acceptance and disposal requirements vary by location and facility.
Follow local authority guidance, particularly for batteries,
electronics, chemicals, medical waste, and other hazardous materials.

------------------------------------------------------------------------

## 🏗️ Technology Stack

  Layer                       Technology
  --------------------------- ---------------------------
  Frontend                    React, TypeScript, Vite
  Backend                     Python, AWS Lambda
  API                         Amazon API Gateway
  Database / action storage   Amazon DynamoDB
  AI text and vision          Groq API
  AI artwork generation       Pollinations AI
  Infrastructure deployment   AWS SAM
  Cloud platform              Amazon Web Services (AWS)
  Version control             Git and GitHub

------------------------------------------------------------------------

## 📁 Project Structure

``` text
ecoloop-ai/
├── backend/
│   └── handler.py
├── frontend/
│   ├── src/
│   │   ├── App.tsx
│   │   ├── App.css
│   │   └── api.ts
│   ├── .env.example
│   └── package.json
├── infrastructure/
│   └── template.yaml
├── amplify.yml
├── samconfig.toml
└── README.md
```

This highlights the main application and deployment files; additional
project files may also be present.

------------------------------------------------------------------------

## ⚙️ Getting Started

### Prerequisites

-   Node.js and npm
-   Python 3.13 (or the Python version configured for the Lambda
    runtime)
-   AWS CLI
-   AWS SAM CLI
-   Git

### 1. Clone the repository

``` bash
git clone https://github.com/kavibharathi1001/ecoloop-ai.git
cd ecoloop-ai
```

### 2. Configure the frontend

Create `frontend/.env.local`:

``` env
VITE_API_BASE_URL=https://YOUR_API_GATEWAY_BASE_URL
```

Replace the placeholder with your deployed API Gateway base URL. Do not
add private API keys to frontend environment variables: Vite variables
are exposed to the browser.

### 3. Install frontend dependencies

``` bash
cd frontend
npm ci
```

### 4. Run locally

``` bash
npm run dev
```

Open the local URL printed by Vite.

### 5. Build the frontend

``` bash
npm run build
```

The production build is generated in `frontend/dist`.

------------------------------------------------------------------------

## ☁️ Backend and AWS Deployment

The backend is designed for AWS Lambda and Amazon API Gateway, with
DynamoDB used for action-related storage.

The infrastructure template is located at
`infrastructure/template.yaml`.

Validate the SAM template:

``` bash
sam validate --lint --template-file infrastructure/template.yaml
```

Build the SAM application:

``` bash
sam build --template-file infrastructure/template.yaml
```

For deployment, configure AWS credentials securely and follow the
parameter requirements in the SAM template. Supply AI provider secrets
through secure deployment parameters or an appropriate
secrets-management solution.

**Security notes:** - Never commit `.env` files, API keys, access
tokens, or AWS credentials. - Do not expose Groq or Pollinations API
keys in frontend code. - Restrict API access and configure CORS for the
intended frontend origin. - Apply appropriate validation, request-size
limits, and monitoring to API endpoints. - Review cloud usage and
provider pricing before making the service publicly available.

------------------------------------------------------------------------

## 🧪 Testing

Run backend unit tests from the repository root:

``` bash
py -3.13 -m unittest test_handler -v
```

Run the frontend production build:

``` bash
cd frontend
npm run build
```

Also test the deployed application end-to-end, including image analysis,
recycling guidance, chat, and artwork generation. External AI services
and cloud resources must be configured for live integration tests.

------------------------------------------------------------------------

## 🔐 Environment Variables

### Frontend

  Variable              Purpose
  --------------------- --------------------------------------
  `VITE_API_BASE_URL`   Base URL of the deployed API Gateway

### Backend

  Variable                 Purpose
  ------------------------ -----------------------------------------------
  `ACTIONS_TABLE`          DynamoDB table used for action-related data
  `GROQ_API_KEY`           Secret key for Groq AI services
  `GROQ_MODEL`             Model identifier used by the Groq integration
  `POLLINATIONS_API_KEY`   Secret key for AI artwork generation
  `ALLOWED_ORIGIN`         Permitted frontend origin for CORS
  `DYNAMODB_ENDPOINT`      Optional DynamoDB endpoint configuration

Set backend secrets only in secure backend or deployment configuration.
Never publish their values in this repository or README.

------------------------------------------------------------------------

## 🛣️ Roadmap

-   [ ] Expand detailed recycling instructions for each waste category.
-   [ ] Add searchable waste-item and material guides.
-   [ ] Expand practical upcycling project instructions.
-   [ ] Add household waste-planning checklists.
-   [ ] Introduce student sustainability challenges.
-   [ ] Improve recycling-centre discovery using verified local data.
-   [ ] Expand waste-reduction tracking with clear calculation methods.
-   [ ] Improve accessibility and multilingual support.
-   [ ] Add further testing, monitoring, and deployment automation.

------------------------------------------------------------------------

## 🌱 Expected Environmental Value

EcoLoop AI is intended to:

-   Improve awareness of waste segregation and responsible disposal.
-   Encourage reuse, repair, and recycling where appropriate.
-   Promote safer handling of electronic and hazardous waste.
-   Make environmental learning more interactive.
-   Help users record and reflect on their sustainability activities.

Environmental impact figures should be based on recorded quantities and
transparent, documented calculation assumptions. Estimates should not be
presented as independently verified outcomes.

------------------------------------------------------------------------

## 🤝 Contributing

Contributions, suggestions, and issue reports are welcome.

1.  Fork the repository.

2.  Create a feature branch:

    ``` bash
    git checkout -b feature/your-feature-name
    ```

3.  Make your changes and run relevant tests.

4.  Commit your changes:

    ``` bash
    git commit -m "feat: describe your change"
    ```

5.  Push your branch and open a Pull Request.

Please avoid committing credentials, local environment files, generated
build output, or personal data.

------------------------------------------------------------------------

## 📜 License

No license has been specified yet. Unless a license is added to this
repository, the project should not be assumed to be available for
unrestricted reuse, modification, or redistribution.

------------------------------------------------------------------------

## 👩‍💻 Project

**EcoLoop AI**\
**Tagline:** *Turn Waste into Worth. Build a Sustainable Future.*

**GitHub:** https://github.com/kavibharathi1001/ecoloop-ai

Built to encourage smarter waste management and a more sustainable
future through AI and cloud technology.
