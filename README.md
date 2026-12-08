# Salesforce Consumption Cards Tracker

Salesforce components for the Consumption Cards Tracker, in Salesforce DX source format.

## How to push your components

```bash
git clone https://github.com/Jashuva-P/Salesforce-Consumption-Cards-Tracker.git
cd Salesforce-Consumption-Cards-Tracker
git checkout -b feature/your-change
```

Copy your components into `force-app/main/default/` (`classes`, `lwc`, `objects` and so on),
or retrieve them from your org:

```bash
sf project retrieve start --metadata ApexClass:YourClass LightningComponentBundle:yourComponent --target-org <alias>
```

Then commit, push and open a pull request into `main`:

```bash
git add force-app
git commit -m "Add consumption card components"
git push -u origin feature/your-change
```

Do not commit passwords, tokens or org auth files.
