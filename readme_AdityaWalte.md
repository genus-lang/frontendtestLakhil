Aditya Walte - Website Understanding (Components + Translations)
What I understood about the website
This is an NGO website with many informational pages (home, about, contact, FAQ, donate, programs, impact, etc.).
It also includes store-related flows like products, cart, checkout, and account pages.
The frontend is structured so pages are built from reusable UI blocks and translated text data.
Components understanding
Reusable UI parts are organized as components.
Common shared components like header, footer, chatbot, and section blocks are reused across many pages.
Feature-specific components are grouped by area, for example:
Donate section components
FAQ section components
Contact section components
Store section components
This approach reduces duplicate code and keeps UI consistent.
Translations understanding
Text for pages is maintained in translation files.
Different translation objects exist for different sections/pages (FAQ, Donate, Contact, Home, Store, etc.).
Language is selected from global language context.
Views/components pick the right text using translation keys based on the current language.