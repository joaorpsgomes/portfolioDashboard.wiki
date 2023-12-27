The overall architecture of the project will be as follow:


![Untitled Diagram drawio](https://github.com/joaorpsgomes/portfolioDashboard/assets/32879917/7c5d2331-3ef6-4e5e-93b3-ba061cfce12b)

The Main components are:
* Portfolio: This is the main application
* Logger: Library to print logs. Should log to the journal as well as to the standard output
* Portfolio Updater: Library that manages all other updaters:
    * Stock Updater: Library to update all stocks entries
    * Crypto Updater: Library to update crypto entries
    * CA Updater: Library to update all "Certificados de aforro" and "Certificados de tesouro"
** databaseWrapper: Library to interact with a database(In this case MySQL)
* Grafanna Server: Library that receives data from a grafana page