# VESTA CUSTOMER — Installation guide / Guide d'installation

## English

1. Download the installer and matching SHA-256 checksum from the official [Releases](https://github.com/Vesta-Safety/releases/releases) page. Read that release's notes and compatibility requirements.
2. In Windows PowerShell, run `Get-FileHash -LiteralPath 'C:\path\to\installer.exe' -Algorithm SHA256`. Compare the result with the published checksum. Do not proceed if it differs.
3. Run `Get-AuthenticodeSignature -LiteralPath 'C:\path\to\installer.exe'`. Verify that the status is `Valid` and the signer matches the signing identity approved for that release. A downloadable public certificate alone is not proof of trust. Do not bypass Windows signature or trust warnings.
4. Close VESTA applications using their Quit commands before upgrading. Finish active operations and use the supported secure Gateway shutdown if required. Do not forcibly terminate security or database processes.
5. Run the installer and select the correct mode: first installation for a new site, or reinstall/upgrade for an existing site. Do not select first installation to resolve an upgrade error. Keep approved backups of existing site state.
6. Follow Site Console instructions for authorised administration, licence activation and Checkup. Do not share passwords, PINs or cryptographic secrets. Report failed checks through your agreed private support channel.

## Français

1. Téléchargez l'installateur et son empreinte SHA-256 depuis la page officielle [Releases](https://github.com/Vesta-Safety/releases/releases). Consultez les notes de version et les prérequis associés.
2. Dans Windows PowerShell, exécutez `Get-FileHash -LiteralPath 'C:\chemin\installateur.exe' -Algorithm SHA256`. Comparez le résultat à l'empreinte publiée. Ne poursuivez pas en cas de différence.
3. Exécutez `Get-AuthenticodeSignature -LiteralPath 'C:\chemin\installateur.exe'`. Vérifiez que le statut est `Valid` et que le signataire correspond à l'identité approuvée pour cette version. Un certificat public téléchargeable ne constitue pas à lui seul une preuve de confiance. Ne contournez pas les avertissements de signature ou de confiance Windows.
4. Avant une mise à jour, terminez vos opérations et fermez les applications VESTA via leur commande Quitter. Utilisez l'arrêt sécurisé du Gateway si nécessaire. Ne forcez pas l'arrêt des processus de sécurité ou de base de données.
5. Lancez l'installateur et choisissez le mode approprié : première installation pour un site neuf, réinstallation/mise à jour pour un site existant. Ne choisissez pas la première installation pour résoudre une erreur de mise à jour. Conservez les sauvegardes approuvées de votre site.
6. Suivez les instructions de la Site Console concernant l'administration autorisée, l'activation de licence et le Checkup. Ne transmettez aucun mot de passe, PIN ou secret cryptographique. Signalez les échecs via votre canal privé de support convenu.
