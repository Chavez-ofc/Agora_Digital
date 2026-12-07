# Agora Digital

<p align="center">
  <img src="Logotipo1.png" alt="Agora Digital logo" width="420">
</p>

**Agora Digital** is an academic platform designed to increase public participation in the development of Lorena. It allows users to submit criticism and suggestions, view contribution summaries, and track whether reported issues have been resolved.

This repository contains the official web portal and a Python application built with Flet.

## Features

- User registration and authentication
- Submission of criticism and suggestions
- Automatic summaries of contributions
- Public submission records
- Resolution status tracking
- Responsive interface for browsers
- Cross-platform application built with Flet
- Supabase integration

## Technologies

- **HTML, CSS, and JavaScript** — official web portal
- **Python** — application and data integration
- **Flet** — application interface
- **Supabase** — authentication, database, and serverless functions
- **GitHub Pages** — static portal hosting

## Project structure

```text
Agora_Digital/
├── index.html              # Official web portal
├── Logotipo1.png           # Project logo
├── .github/                # GitHub configuration and workflows
└── Aplication/
    ├── app.py              # Application interface and main flow
    ├── main.py             # Supabase integration and data processing
    ├── requirements.txt    # Python dependencies
    └── assets/             # Application visual assets
```

## Web portal

The portal contains responsive tabs presenting:

- project information;
- installation instructions;
- the Android application download link; and
- a simulated view of official data.

To open the portal locally, open `index.html` in a browser or serve the repository with a static server.

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Running the Python application

### Requirements

- Python 3.10 or later
- pip

### Installation

```bash
git clone https://github.com/Chavez-ofc/Agora_Digital.git
cd Agora_Digital/Aplication
pip install -r requirements.txt
```

### Execution

```bash
python app.py
```

Flet starts the application, which can be run as a desktop application or packaged for Android according to the Flet environment configuration.

## Data integration

The application uses Supabase for:

- user authentication;
- storing criticism and suggestions;
- generating summaries;
- retrieving submissions; and
- updating issue resolution status.

Connection credentials are currently stored in the source files. Before public distribution, use environment variables and properly configured Supabase security rules to avoid exposing private credentials.

> **Note:** The **Official Data** tab in the portal is a simulation. It does not necessarily represent official records from the city of Lorena.

## Download

The Android application is distributed through the **Download Now** button in the project's official portal.

For manual installation:

1. Enable installation from unknown sources on Android.
2. Download the `.apk` file.
3. Open the file from notifications or the `Downloads` folder.
4. Confirm the installation.

## Academic project

Agora Digital is an academic project developed by **Pedro Henrique Bielsa Bueno**, a student of Physics Engineering, as part of a Project Integrator course activity.

## Contributing

Contributions are welcome:

1. Fork the project.
2. Create a branch for your change.
3. Commit clear, focused changes.
4. Submit a pull request.

## License

No license has been specified for this project. Contact the author before commercially reuse or redistribution.

## Contact

- Repository: [github.com/Chavez-ofc/Agora_Digital](https://github.com/Chavez-ofc/Agora_Digital)
- Instagram: [@agora_digital_ofc](https://www.instagram.com/agora_digital_ofc/?hl=pt-br)
