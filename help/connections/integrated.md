---
audience: end-user
title: Créer et gérer des connexions avec des bases de données fédérées depuis l’interface d’utilisation d’Experience Platform
description: Découvrez comment créer et gérer des connexions avec des bases de données fédérées dans l’interface d’utilisation d’Experience Platform.
TQID: https://experienceleague.adobe.com/6-pzawt2ndn2MKLyYLXPMy-ec1SIOsQI5frTt9IqOX0
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: fc7979f3-56c3-43ca-9784-f1ea3dc69c4b
    internal-label: Integrations
topic_v2:
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 10dcdd07bea2a69db4f2413faa7979d3c58de318
workflow-type: tm+mt
source-wordcount: '4460'
ht-degree: 98%
---
# Créer des connexions dans l’interface d’utilisation d’Experience Platform

>[!AVAILABILITY]
>
>La nouvelle expérience de connexions unifiées n’est disponible que pour certains clients. Pour plus d’informations, contactez l&#39;assistance clientèle Adobe.
>
>Si vous n’avez pas accès à la nouvelle expérience de connexions, lisez la [vue d’ensemble des connexions](./home.md).
>
>Pour accéder aux connexions, vous devez disposer de l’une des autorisations suivantes :
>
>-**Gestion de la base de données fédérées**
>-**Affichage de la base de données fédérées**
>
>Pour plus d’informations sur les autorisations requises, lisez le [guide du contrôle d’accès](/help/governance-privacy-security/access-control.md).

La composition d’audiences fédérées Experience Platform permet de créer et d’enrichir des audiences à partir d’entrepôts de données tiers et d’importer les audiences dans Adobe Experience Platform.

## Bases de données prises en charge {#supported-databases}

>[!CONTEXTUALHELP]
>id="platform_sources_snowflake_privatekey"
>title="Clé privée"
>abstract="Contenu vide temporaire."

>[!CONTEXTUALHELP]
>id="platform_sources_snowflake_keyfilepath"
>title="Chemin d’accès au fichier de clé"
>abstract="Contenu vide temporaire."

Pour travailler avec votre base de données fédérée et Adobe Experience Platform, vous devez d’abord établir une connexion entre les deux sources. Avec la composition d’audiences fédérées, vous pouvez vous connecter aux bases de données suivantes.

- Amazon Redshift
- Azure Synapse Analytics
- DataBricks
- Google BigQuery
- Microsoft Fabric
- Oracle
- Snowflake
- Teradata
- Vertica Analytics

## Créer une connexion {#create}

>[!CONTEXTUALHELP]
>id="platform_sources_serverip"
>title="Adresse IP du serveur"
>abstract="Les adresses IP à placer sur la liste autorisée pour se connecter à la base de données."

Pour créer une connexion, sélectionnez **[!UICONTROL Sources]** dans la section **[!UICONTROL Connexions]**.

Le catalogue Sources s’affiche. Sélectionnez **[!UICONTROL Données fédérées]** pour afficher la liste des bases de données fédérées disponibles pour votre organisation.

![La section Données fédérées du catalogue des sources est mise en surbrillance.](/help/connections/assets/integrated/federated-data-sources.png)

Une fois que vous avez sélectionné le type de base de données fédérée, sélectionnez **[!UICONTROL Configurer]** si vous établissez une nouvelle connexion ou **[!UICONTROL Ajouter des données]** si vous utilisez une connexion existante.

La page Connexion au compte s’affiche. Vous pouvez soit utiliser un **compte existant**, soit créer un **nouveau** compte.

### Compte existant {#existing-account}

Si vous sélectionnez **[!UICONTROL Compte existant]**, vous pouvez choisir l’une des connexions source créées précédemment.

![Un exemple de la section Comptes existants s’affiche.](/help/connections/assets/integrated/existing-account.png)

>[!NOTE]
>
>Pour demander une connectivité sécurisée à l’aide d’un lien privé ou d’un VPN, vous **devez** disposer d’une licence Privacy and Security Shield ou Healthcare Shield.

### Nouveau compte {#new-account}

Si vous sélectionnez **[!UICONTROL Nouveau compte]**, la page des détails de la connexion s’affiche. Sur celle-ci, vous pouvez définir les détails de votre connexion, y compris le nom, la description et les informations d’authentification du compte. La section Authentification du compte diffère en fonction du type de base de données précédemment choisi.

>[!BEGINTABS]

>[!TAB Amazon Redshift]

>[!AVAILABILITY]
>
>Seuls Amazon Redshift AWS, Amazon Redshift Spectrum et Amazon Redshift sans serveur sont pris en charge.
>
>En outre, l’accès sécurisé à votre entrepôt de données externe Amazon Redshift par le biais d’un lien privé est pris en charge.

Après avoir sélectionné Amazon Redshift, vous pouvez ajouter les détails suivants :

| Champ | Description |
| ----- | ----------- |
| Serveur | Nom de la source de données. |
| Compte | Nom d’utilisateur ou d’utilisatrice du compte. |
| Mot de passe | Mot de passe du compte. |
| Base de données | Nom de la base de données. Si cette information est spécifiée dans le nom du serveur, vous pouvez laisser ce champ vide. |
| Schéma de travail | Nom du schéma de base de données à utiliser pour les tables de travail. Vous trouverez plus d’informations sur cette fonctionnalité dans la [documentation sur les schémas Amazon](https://docs.aws.amazon.com/redshift/latest/dg/r_Schemas_and_tables.html){target="_blank"}.<br/><br/>**Remarque :** vous pouvez utiliser n’importe quel schéma de la base de données, y compris les schémas utilisés pour le traitement temporaire des données, à condition que vous disposiez des autorisations requises pour vous connecter à ce schéma. Cependant, vous **devez** utiliser des schémas de travail distincts lors de la connexion de plusieurs sandbox à la même base de données. |

>[!TAB Azure Synapse Analytics]

>[!NOTE]
>
>Si vous souhaitez créer une connexion sécurisée à l’aide d’Azure Synapse Analytics, contactez votre représentant ou représentante de l’assistance clientèle Adobe.

Après avoir sélectionné Azure Synapse Analytics, vous pouvez ajouter les détails suivants :

| Champ | Description |
| ----- | ----------- |
| Serveur | URL du serveur Azure Synapse. |
| Compte | ID d’application (**ID client**) de l’enregistrement de l’application Azure. |
| Mot de passe | Valeur du **Secret client** de l’application Azure. |
| Base de données | Nom de la base de données. Si cette information est spécifiée dans le nom du serveur, vous pouvez laisser ce champ vide. |
| Options | Options supplémentaires pour la connexion. Pour Azure Synapse Analytics, vous pouvez spécifier le type d’authentification pris en charge par le connecteur. Actuellement, la composition d’audiences fédérées prend en charge `ActiveDirectoryMSI`. Pour plus d’informations sur les chaînes de connexion, consultez la section [Exemples de chaînes de connexion de la documentation Microsoft](https://learn.microsoft.com/fr-fr/sql/connect/odbc/using-azure-active-directory?view=sql-server-ver15#example-connection-strings){target="_blank"}. |

Vous pouvez également configurer en toute sécurité votre connexion Azure Synapse Analytics à l’aide de l’authentification du Principal de service. Vous devez utiliser l’authentification du Principal de service pour les intégrations de niveau production ainsi que pour les scénarios d’automatisation.

+++ Conditions préalables

Avant de configurer votre authentification du Principal de service, notez les conditions préalables suivantes :

- Un abonnement Azure avec accès à Microsoft Entra ID
- Un espace de travail et une base de données Azure Synapse
- Autorisation de créer l’enregistrement de l’application
- Autorisation de gérer les rôles de base de données Azure Synapse
- Autorisation de mettre à jour les configurations de Base de données fédérées

+++

Dans le portail Azure, vous devrez d’abord créer un enregistrement d’application. Sélectionnez **Enregistrer** après avoir attribué un nom unique à l’application. La page **Vue d’ensemble** s’affiche. Veillez à noter les valeurs **ID d’application (client)** et **ID de répertoire (locataire)**.

![L’identifiant (client) d’application dans la page de vue d’ensemble est mis en surbrillance.](/help/connections/assets/home/azure-client-id.png)

Dans l’application nouvellement enregistrée, sélectionnez **Certificats et secrets**. À partir de là, sélectionnez **Nouveau secret client** dans la section **Secrets client** pour créer un secret client. Après avoir fourni une description et une date d’expiration, sélectionnez **Ajouter** pour générer le secret client.

>[!IMPORTANT]
>
>Après avoir généré votre secret client, copiez et stockez en toute sécurité votre **valeur du secret client**. Cette valeur **ne sera plus** visible.

Maintenant que vous avez généré votre secret client, vous devez vous assurer que vous avez accordé l’identité **Service principal** à la ressource.

Pour plus d’informations sur l’attribution d’identités aux ressources, consultez le guide [Identités gérées pour Azure Synapse Analytics](https://learn.microsoft.com/fr-fr/azure/synapse-analytics/synapse-service-identity).

Puisque vous avez terminé toutes vos configurations côté Azure, vous pouvez maintenant configurer vos configurations côté Composition d‘audience fédérée.

Dans votre connexion Azure Synapse, définissez les détails de configuration suivants :

| Champ | Description |
| ----- | ----------- |
| Serveur | URL du serveur Azure Synapse. |
| Compte | ID d’application (**ID client**) de l’enregistrement de l’application Azure. |
| Mot de passe | Valeur du **Secret client** de l’application Azure. |
| Base de données | Nom de la base de données. Si cette information est spécifiée dans le nom du serveur, vous pouvez laisser ce champ vide. |
| Options | Options supplémentaires pour la connexion. Pour utiliser l’authentification du Principal de service, vous devez définir `Authentication="ActiveDirectoryServicePrincipal"`. |

>[!TAB DataBricks]

>[!NOTE]
>
>L’accès sécurisé à votre entrepôt de données DataBricks externe par le biais d’un lien privé est pris en charge. Cela inclut des connexions sécurisées aux bases de données Databricks hébergées sur Amazon Web Services (AWS) via un lien privé et aux bases de données DataBricks hébergées sur Microsoft Azure via un VPN. Contactez votre représentant ou représentante Adobe pour obtenir de l’aide sur la configuration de l’accès sécurisé.

Après avoir sélectionné DataBricks, vous pouvez choisir la méthode d’authentification à utiliser lors de la connexion à la composition d’audiences fédérées.

Si vous sélectionnez **[!UICONTROL Authentification simple]**, vous pouvez ajouter les informations de connexion suivantes :

| Champ | Description |
| ----- | ----------- |
| Serveur | Le nom du serveur DataBricks. |
| Mot de passe | Jeton d’accès du serveur DataBricks. Pour plus d’informations sur cette valeur, consultez la [documentation de DataBricks sur les jetons d’accès personnel](https://docs.databricks.com/aws/fr/dev-tools/auth/pat){target="_blank"}. |

Si vous sélectionnez **[!UICONTROL Code d’authentification OAuth2]**, vous pouvez ajouter les informations suivantes :

| Champ | Description |
| ----- | ----------- |
| Serveur | Le nom du serveur DataBricks. |
| Identifiant client | Identifiant client de votre serveur DataBricks. Ce champ est utilisé pour identifier l’application lors de l’authentification OAuth 2.0 et agit comme un nom d’utilisateur pour votre projet. |
| Secret client | Secret client de votre serveur DataBricks. Cette information d’identification confidentielle est émise avec l’identifiant client et agit comme un mot de passe pour votre projet. |
| Étendue d’accès | Informations préremplies qui répertorient les étendues pour lesquelles votre jeton OAuth est autorisé dans votre serveur DataBricks. |

Si vous sélectionnez **[!UICONTROL Authentification par Principal de service]**, vous pouvez ajouter les informations de connexion suivantes :

| Champ | Description |
| ----- | ----------- |
| Serveur | Le nom du serveur DataBricks. |
| Identifiant client | Identifiant client de votre serveur DataBricks. Ce champ agit comme un nom d’utilisateur pour votre projet. |
| Secret client | Secret client de votre serveur DataBricks. Ce champ agit comme un mot de passe pour votre projet. |

Après avoir saisi vos informations de connexion, vous pouvez ajouter les informations suivantes :

| Champ | Description |
| ----- | ----------- |
| Chemin HTTP | Chemin d’accès à votre cluster ou entrepôt de données. Pour plus d’informations sur le chemin d’accès, consultez la [documentation de DataBricks sur les détails de connexion](https://docs.databricks.com/aws/fr/integrations/compute-details){target="_blank"}. |
| Catalogue | Nom du catalogue DataBricks. Pour plus d’informations sur les catalogues dans DataBricks, consultez la [documentation de DataBricks sur les catalogues](https://docs.databricks.com/aws/fr/catalogs/){target="_blank"}. |
| Schéma de travail | Nom du schéma de base de données à utiliser pour les tables de travail. <br/><br/>**Remarque :** vous pouvez utiliser **n’importe quel** schéma de la base de données, y compris les schémas utilisés pour le traitement temporaire des données, à condition que vous disposiez des autorisations requises pour vous connecter à ce schéma. Cependant, vous **devez** utiliser des schémas de travail distincts lors de la connexion de plusieurs sandbox à la même base de données. |
| Options | Options supplémentaires pour la connexion. Les options disponibles sont répertoriées dans le tableau suivant. |

Pour DataBricks, vous pouvez définir les options supplémentaires suivantes :

| Options | Description |
| ------- | ----------- |
| TimeZoneName | Nom du fuseau horaire à utiliser. Cette valeur représente le paramètre de session `TIMEZONE`. Pour plus d’informations sur les fuseaux horaires, consultez la [documentation de DataBricks sur les fuseaux horaires](https://docs.databricks.com/aws/fr/sql/language-manual/parameters/timezone#:~:text=The%20system%20default%20is%20UTC%20.){target="_blank"}. |

>[!TAB Google BigQuery]

>[!NOTE]
>
>Un accès sécurisé à votre entrepôt de données Google BigQuery externe via un VPN est pris en charge.

Après avoir sélectionné Google BigQuery, vous pouvez choisir la méthode d’authentification à utiliser lors de la connexion avec la composition d’audiences fédérées.

Si vous sélectionnez **[!UICONTROL Authentification simple]**, vous pouvez ajouter les informations de connexion suivantes :

| Champ | Description |
| ----- | ----------- |
| Compte de service | Adresse e-mail de votre compte de service. Pour plus d’informations, consultez la [documentation sur le compte de service Google Cloud](https://cloud.google.com/iam/docs/service-accounts-create){target="_blank"}. |
| Chemin d’accès au fichier de clé | Collez l’intégralité du contenu JSON du fichier de clé du compte de service cloud Google tel que téléchargé depuis Google Cloud. Incluez l’objet JSON entier, de l’accolade ouvrante (`{`) à l’accolade fermante (`}`).<br><br>**Important :** Le champ **Chemin d’accès au fichier de clé** attend le contenu JSON complet du fichier de clé de compte de service, et non un chemin d’accès au fichier. Ne saisissez pas de chemin d’accès au fichier, de contenu JSON partiel ou de version modifiée du fichier de clé. |

Si vous sélectionnez **[!UICONTROL Code d’autorisation OAuth2]**, vous pouvez ajouter les informations de connexion suivantes :

>[!NOTE]
>
>Avant de vous connecter à Google BigQuery à l’aide d’OAuth 2.0, vous devez configurer votre URL de redirection dans votre projet Google Cloud. Ajoutez l’URL de redirection `https://fac-oauth.adobe.io/oauth` à votre projet Google Cloud sous la configuration de votre identifiant client OAuth 2.0.

| Champ | Description |
| ----- | ----------- |
| Identifiant client | Identifiant client de votre projet Google BigQuery. Ce champ agit comme un nom d’utilisateur pour votre projet. |
| Secret client | Secret client de votre projet Google BigQuery. Ce champ agit comme un mot de passe pour votre projet. |
| Étendue d’accès | Informations préremplies qui répertorient les étendues pour lesquelles votre jeton OAuth est autorisé dans vos ressources Google Cloud. |

Sélectionnez **[!UICONTROL Se connecter]** pour terminer votre authentification.

Si vous sélectionnez **[!UICONTROL WIF]**, vous n’avez **pas** besoin de fournir d’identifiants de connexion. Cependant, vous **devez** ajouter la configuration de la bibliothèque cliente en tant que **[!UICONTROL chemin d’accès au fichier de configuration]**. Pour plus d’informations sur la configuration de la bibliothèque cliente, consultez la [section Configuration de Google BigQuery (fédération des identités de charge de travail)](#wif-configuration).

Après avoir saisi vos informations de connexion, vous pouvez ajouter les détails suivants :

| Champ | Description |
| ----- | ----------- |
| Projet | ID de votre projet. Pour plus d’informations, consultez la [documentation sur le projet Google Cloud](https://cloud.google.com/resource-manager/docs/creating-managing-projects){target="_blank"}. |
| Jeu de données | Nom du jeu de données. Pour plus d’informations, consultez la [documentation sur le jeu de données Google Cloud](https://cloud.google.com/bigquery/docs/datasets-intro){target="_blank"}. |
| Chemin d’accès au fichier de configuration | Fichier de configuration envoyé au serveur. Seuls les fichiers `json` sont pris en charge. |
| Emplacement du compartiment Google | Emplacement de votre compartiment Google. Vous ne devez ajouter ce champ que si vous utilisez l’activité **Changement de dimension** dans votre composition. Pour plus d’informations, consultez la [documentation sur les emplacements de compartiment Google Cloud](https://docs.cloud.google.com/storage/docs/locations){target="_blank"}. |
| Utiliser le connecteur d’API REST | Un bouton bascule qui permet d’utiliser le connecteur d’API REST. Cette option est **uniquement** disponible si vous utilisez l’authentification simple. |
| Options | Options supplémentaires pour la connexion. Les options disponibles sont répertoriées dans le tableau suivant. |

Pour Google BigQuery, vous pouvez définir les options supplémentaires suivantes :

| Options | Description |
| ------- | ----------- |
| ProxyType | Type de proxy utilisé pour la connexion à BigQuery. Les valeurs acceptées comprennent `HTTP`, `http_no_tunnel`, `socks4` et `socks5`. |
| ProxyHost | Nom d’hôte ou adresse IP où le proxy peut être atteint. |
| ProxyUid | Numéro de port sur lequel le proxy s’exécute. |
| ProxyPwd | Mot de passe du proxy. |
| bgpath | **Remarque :** cela s’applique uniquement à l’**outil de chargement en masse** (SDK Cloud).<br/><br/> Chemin d’accès au répertoire de classe du SDK Cloud sur le serveur. Vous ne devez le définir que si vous avez déplacé le répertoire `google-cloud-sdk` vers un autre emplacement ou si vous souhaitez éviter d’utiliser la variable PATH. |
| GCloudConfigName | **Remarque :** cela s’applique uniquement à l’**outil de chargement en masse** (SDK Cloud) au-delà de la version 7.3.4.<br/><br/> Nom de la configuration qui stocke les paramètres pour le chargement des données. Par défaut, la valeur est `accfda`. |
| GCloudDefaultConfigName | **Remarque :** cela s’applique uniquement à l’**outil de chargement en masse** (SDK Cloud) au-delà de la version 7.3.4.<br/><br/> Nom de la configuration temporaire pour recréer la configuration principale de chargement des données Par défaut, la valeur est `default`. |
| GCloudRecreateConfig | **Remarque :** cela s’applique uniquement à l’**outil de chargement en masse** (SDK Cloud) au-delà de la version 7.3.4.<br/><br/> Valeur booléenne qui vous permet de décider si le mécanisme de chargement en masse doit recréer, supprimer ou modifier automatiquement les configurations de SDK Google Cloud. Si cette valeur est définie sur `false`, le mécanisme de chargement en masse charge les données à l’aide d’une configuration existante sur la machine. Si cette valeur est définie sur `true`, assurez-vous que votre configuration est correctement définie. Dans le cas contraire, l’erreur `No active configuration found. Please either create it manually or remove the GCloudRecreateConfig option` s’affiche et le mécanisme de chargement revient au mécanisme de chargement par défaut. |
| **restEndpoint** | Point d’entrée de votre proxy Apigee. Vous ne devez l’utiliser que si vous utilisez le connecteur d’API REST avec le proxy Apigee. Si vous utilisez le proxy Apigee, activez le paramètre **Utiliser le connecteur d’API REST**. Pour plus d’informations sur la configuration, consultez la section [Prise en charge de la passerelle Google BigQuery Apigee](#apigee). |

>[!TAB Microsoft Fabric]

Après avoir sélectionné Microsoft Fabric, vous pouvez ajouter les détails suivants :

| Champ | Description |
| ----- | ----------- |
| Serveur | URL du serveur Microsoft Fabric. |
| ID de l’application | ID de l’application pour Microsoft Fabric. Pour plus d’informations sur l’ID de l’application, consultez la [documentation de Microsoft Fabric sur la configuration de l’application](https://learn.microsoft.com/fr-fr/fabric/workload-development-kit/create-entra-id-app){target="_blank"}. |
| Secret client | Secret client de l’application. Pour plus d’informations sur le secret client, consultez la [documentation de Microsoft Fabric sur la configuration de l’application](https://learn.microsoft.com/fr-fr/fabric/workload-development-kit/create-entra-id-app#step-8-generate-a-secret-for-your-application){target="_blank"}. |
| Options | Options supplémentaires pour la connexion. Les options disponibles sont répertoriées dans le tableau suivant. |

Pour Microsoft Fabric, vous pouvez définir les options supplémentaires suivantes :

| Option | Description |
| ------ | ----------- |
| Authentification | Type d’authentification utilisé par le connecteur. Les valeurs prises en charge comprennent : `ActiveDirectoryMSI`. Pour plus d’informations, consultez la [documentation de Microsoft sur la connectivité de l’entrepôt de données](https://learn.microsoft.com/fr-fr/fabric/data-warehouse/connectivity){target="_blank"}. |

>[!TAB Oracle]

>[!NOTE]
>
>La composition d’audiences fédérées prend en charge la configuration des connexions fédérées avec les bases de données Oracle de version 11g ou ultérieure et hébergées sur AWS, Azure, Exadata ou un cloud privé (à condition qu’elles soient accessibles par un réseau externe). Si vous avez d’autres questions relatives à la configuration de la base de données Oracle ou si vous devez créer une connexion sécurisée à Oracle, contactez votre représentant ou représentante d’assistance clientèle d’Adobe.

Après avoir sélectionné Oracle, vous pouvez ajouter les détails suivants :

| Champ | Description |
| ----- | ----------- |
| Serveur | URL du serveur Oracle. |
| Compte | Nom d’utilisateur ou d’utilisatrice du compte. |
| Mot de passe | Mot de passe du compte. |

>[!TAB Snowflake]

>[!NOTE]
>
>L’accès sécurisé à votre entrepôt de données Snowflake externe par le biais d’un lien privé est pris en charge. Notez que votre compte Snowflake doit être hébergé sur Amazon Web Services (AWS) ou Azure et être situé dans la même région que votre environnement de composition d’audiences fédérées. Veuillez contacter votre représentant ou représentante Adobe pour obtenir de l’aide sur la configuration de l’accès sécurisé à votre compte Snowflake.

Après avoir sélectionné Snowflake, vous pouvez choisir la méthode d’authentification à utiliser lors de la connexion à la composition d’audiences fédérées.

Si vous sélectionnez **[!UICONTROL Authentification simple]**, vous pouvez ajouter les informations de connexion suivantes :

| Champ | Description |
| ----- | ----------- |
| Serveur | Nom du serveur. |
| Utilisateur ou utilisatrice | Nom d’utilisateur ou d’utilisatrice du compte. |
| Mot de passe | Mot de passe du compte. |

Si vous sélectionnez **[!UICONTROL Authentification par paire de clés]**, vous pouvez ajouter les informations de connexion suivantes :

| Champ | Description |
| ----- | ----------- |
| Serveur | Nom du serveur. |
| Utilisateur ou utilisatrice | Nom d’utilisateur ou d’utilisatrice du compte. |
| Clé privée | La clé privée du compte. Seuls les fichiers `.pem` sont pris en charge. |
| Mot de passe | (Facultatif) Le mot de passe du compte. |

Si vous sélectionnez **[!UICONTROL Code d’autorisation OAuth2]**, vous pouvez ajouter les informations de connexion suivantes :

>[!NOTE]
>
>Avant de vous connecter à Snowflake à l’aide d’OAuth 2.0, vous devez configurer votre URL de redirection dans votre objet d’intégration Snowflake OAuth. Ajoutez l’URL de redirection `https://fac-oauth.adobe.io/oauth` à votre configuration de l’intégration OAuth de Snowflake.

| Champ | Description |
| ----- | ----------- |
| Serveur | Nom du serveur. |
| Identifiant client | Identifiant client de votre projet Snowflake. Ce champ agit comme un nom d’utilisateur pour votre projet. |
| Secret client | Secret client de votre projet Snowflake. Ce champ agit comme un mot de passe pour votre projet. |

Sélectionnez **[!UICONTROL Se connecter]** pour terminer votre authentification.

Après avoir saisi vos informations de connexion, vous pouvez ajouter les détails suivants :

| Champ | Description |
| ----- | ----------- |
| Base de données | Nom de la base de données. Si cette information est spécifiée dans le nom du serveur, vous pouvez laisser ce champ vide. |
| Schéma de travail | Nom du schéma de base de données à utiliser pour les tables de travail. <br/><br/>**Remarque :** vous pouvez utiliser **n’importe quel** schéma de la base de données, y compris les schémas utilisés pour le traitement temporaire des données, à condition que vous disposiez des autorisations requises pour vous connecter à ce schéma. Cependant, vous **devez** utiliser des schémas de travail distincts lors de la connexion de plusieurs sandbox à la même base de données. |
| Clé privée | Clé privée codée en Base64 de votre compte Snowflake. Vous pouvez générer des clés privées chiffrées ou non chiffrées. Si vous utilisez une clé privée chiffrée, vous devez également fournir une phrase secrète de clé privée lors de l’authentification auprès d’Experience Platform. Pour plus d’informations, consultez le guide sur la [récupération de votre clé privée Snowflake](https://experienceleague.adobe.com/fr/docs/experience-platform/sources/connectors/databases/snowflake). |
| Phrase secrète de la clé privée | La phrase secrète de la clé privée est une couche de sécurité supplémentaire que vous devez utiliser lors de l’authentification avec une clé privée chiffrée. Il n’est pas nécessaire de saisir une phrase secrète si vous utilisez une clé privée non chiffrée. |
| Options | Options supplémentaires pour la connexion. Les options disponibles sont répertoriées dans le tableau suivant. |

Pour Snowflake, vous pouvez définir les options supplémentaires suivantes :

| Options | Description |
| ------- | ----------- |
| workschema | Nom du schéma de base de données à utiliser pour les tables de travail. |
| TimeZoneName | Nom du fuseau horaire à utiliser. Cette valeur représente le paramètre de session `TIMEZONE`. Le fuseau horaire du système est utilisé par défaut. Pour plus d’informations sur les fuseaux horaires, consultez la [documentation de Snowflake sur les fuseaux horaires](https://docs.snowflake.com/fr/sql-reference/parameters#timezone){target="_blank"}. |
| WeekStart | Jour auquel vous voulez que la semaine commence. Cette valeur représente le paramètre de session `WEEK_START`. Pour plus d’informations sur le début de la semaine, consultez la [documentation de Snowflake sur le paramètre de début de semaine](https://docs.snowflake.com/fr/sql-reference/parameters#week-start){target="_blank"}. |
| UseCachedResult | Valeur booléenne qui détermine si les résultats mis en cache de Snowflake seront utilisés. Cette valeur représente le paramètre de session `USE_CACHED_RESULTS`. Par défaut, cette valeur est définie sur true. Pour plus d’informations sur ce paramètre, consultez la [documentation de Snowflake sur la conservation des résultats](https://docs.snowflake.com/fr/user-guide/querying-persisted-results){target="_blank"}. |
| bulkThreads | Nombre de threads à utiliser pour le chargeur en masse de Snowflake. Plus il y a de threads ajoutés, plus les performances seront meilleures pour les chargements en masse plus volumineux. Par défaut, cette valeur est définie sur 1. |
| chunkSize | Taille de fichier du bloc de chaque chargeur en masse. Lors de l’utilisation avec d’autres threads, vous pouvez améliorer les performances de vos chargements en masse. Par défaut, cette valeur est définie sur 128 Mo. Pour plus d’informations sur les tailles des blocs, consultez la [documentation de Snowflake sur la préparation des fichiers de données](https://docs.snowflake.com/fr/user-guide/data-load-considerations-prepare){target="_blank"}. |
| StageName | Nom d’un environnement d’évaluation interne préconfiguré. Il peut être utilisé dans les chargements en masse au lieu de créer une nouvelle étape temporaire. |

>[!TAB Teradata]

>[!NOTE]
>
>Pour vous connecter à Teradata, vous **devez obligatoirement** remplir différentes conditions préalables, notamment l’installation de pilotes de base de données. Pour plus dʼinformations, contactez votre représentant ou représentante de l’Assistance clientèle Adobe.

Après avoir sélectionné Teradata, vous pouvez ajouter les détails suivants :

| Champ | Description |
| ----- | ----------- |
| Serveur | L’URL du serveur Teradata. |
| Compte | Le nom d’utilisateur ou d’utilisatrice utilisé par la base de données pour la session ODBC (Open Database Connectivity). |
| Mot de passe | Le mot de passe utilisé pour se connecter à la session ODBC. |
| Base de données | Nom de la base de données. |
| Options | Options supplémentaires pour la connexion. Pour Teradata, les deux options indiquées doivent **obligatoirement** être ajoutées. Les options disponibles sont répertoriées dans le tableau suivant. |

Pour Teradata, vous pouvez définir les options supplémentaires suivantes :

| Options | Description |
| ------- | ----------- |
| `workTableSchema` | Le nom du schéma des tables de travail. |
| `ODBCLib` | L’emplacement de la bibliothèque ODBC du système, que vous pouvez utiliser si vous utilisez Teradata conjointement avec une autre ODBC. |

>[!TAB Vertica Analytics]

Après avoir sélectionné Vertica Analytics, vous pouvez ajouter les détails suivants :

| Champ | Description |
| ----- | ----------- |
| Serveur | URL du serveur Vertica Analytics. |
| Compte | Nom d’utilisateur ou d’utilisatrice du compte. |
| Mot de passe | Mot de passe du compte. |
| Base de données | Nom de la base de données. Si cette information est spécifiée dans le nom du serveur, vous pouvez laisser ce champ vide. |
| Schéma de travail | Nom du schéma de base de données à utiliser pour les tables de travail. <br/><br/>**Remarque :** vous pouvez utiliser **n’importe quel** schéma de la base de données, y compris les schémas utilisés pour le traitement temporaire des données, à condition que vous disposiez des autorisations requises pour vous connecter à ce schéma. Cependant, vous **devez** utiliser des schémas de travail distincts lors de la connexion de plusieurs sandbox à la même base de données. |
| Options | Options supplémentaires pour la connexion. Les options disponibles sont répertoriées dans le tableau suivant. |

Pour Vertica Analytics, vous pouvez définir les options supplémentaires suivantes :

| Options | Description |
| ------- | ----------- |
| TimeZoneName | Nom du fuseau horaire à utiliser. Cette valeur représente le paramètre de session `TIMEZONE`. Pour plus d’informations sur les fuseaux horaires, consultez la [documentation de Vertica Analytics sur les fuseaux horaires](https://docs.vertica.com/24.1.x/en/admin/configuring-db/config-procedure/using-time-zones-with/){target="_blank"}. |

>[!ENDTABS]

Après avoir ajouté les détails de la connexion, notez les paramètres supplémentaires suivants :

>[!NOTE]
>
>Pour utiliser la composition d’audiences fédérées pour une base de données, vous devez ajouter à la liste autorisée **toutes** les adresses IP associées à cette base de données.

| Paramètres | Détails |
| -------- | ------- |
| Activer la connexion | Bouton (bascule) booléen qui détermine si la connexion sera automatiquement activée. |
| Adresses IP du serveur | Fenêtre contextuelle qui affiche les adresses IP à placer sur la liste autorisée pour se connecter à la base de données. |
| Connexion de test | Permet de vérifier les détails de votre configuration. |

Vous pouvez maintenant sélectionner **[!UICONTROL Se connecter à la source]** pour configurer les détails du schéma pour la connexion à la base de données.

## Sélection du schéma {#schema-selection}

La page **[!UICONTROL Sélection du schéma]** s’affiche. Sur cette page, vous pouvez définir le schéma de votre connexion à la base de données fédérée.

![Le bouton Ajouter un tableau est mis en surbrillance dans l’écran Ajouter des données.](/help/data-modelling/assets/integrated/select-add-table.png)

Pour plus d’informations sur la configuration des détails du schéma, consultez le [guide des schémas](/help/data-modelling/schemas-integrated.md).

Après avoir choisi vos schémas, sélectionnez **[!UICONTROL Suivant]** pour continuer.

## Examiner {#review}

La page **[!UICONTROL Vérifier]** s’affiche. Sur cette page, vous pouvez consulter les détails de votre connexion à la base de données fédérée. Si les détails semblent corrects, sélectionnez **[!UICONTROL Terminer]** pour créer la connexion.

![La page de vérification s’affiche. Cette page affiche les détails de la connexion et les informations sur les schémas.](/help/connections/assets/integrated/review.png)

La connexion est créée. Une fenêtre contextuelle s’affiche, vous demandant d’**[!UICONTROL Afficher le schéma]** ou de **[!UICONTROL Créer des relations]**. Si vous sélectionnez **[!UICONTROL Afficher le schéma]**, la page [Parcourir le schéma](/help/data-modelling/schemas-integrated.md#edit-a-schema) s’affiche. Si vous sélectionnez **[!UICONTROL Créer des relations]**, la page [Diagramme d’entité](/help/data-modelling/schemas-integrated.md#edit-relationships) s’affiche.

## Modifier la connexion {#edit-connection}

Si vous devez modifier les informations de connexion de la connexion source, sélectionnez **[!UICONTROL Sources]**, puis **[!UICONTROL Comptes]**.

![Le bouton Comptes est mis en surbrillance et affiche la page de navigation des comptes sources.](/help/connections/assets/integrated/select-accounts.png)

La page de navigation des connecteurs source s’affiche. Recherchez le connecteur source à mettre à jour, sélectionnez ![les trois points de suspension](/help/assets/icons/more.png), puis **[!UICONTROL Modifier les détails]**.

![Le bouton Modifier les détails est mis en surbrillance.](/help/connections/assets/integrated/select-edit-details.png)

La fenêtre contextuelle **[!UICONTROL Modifier les détails du compte]** s’affiche. Sur cette fenêtre contextuelle, vous pouvez mettre à jour les détails de la connexion source à la base de données fédérée.

![La fenêtre contextuelle Modifier les détails du compte s’affiche.](/help/connections/assets/integrated/edit-account-details.png)

## Annexe {#appendix}

L’annexe suivante décrit comment configurer les connexions du côté du compte externe.

### Configuration de Google BigQuery (fédération d’identités de charge de travail) {#wif-configuration}

Avant de configurer la configuration de votre plateforme Google Cloud, vous devez disposer des valeurs suivantes :

- Identifiant de compte AWS
  - Contactez votre représentant ou représentante Adobe pour obtenir cette valeur.
- Le nom du rôle IAM AWS
  - Le nom du rôle AWS IAM respecte le format suivant : `arn:aws:iam::<ADOBE_AWS_ACCOUNT_ID>:role/fac-<CUSTOMER_IMS_ORG_ID>`

Dans la console de Google Cloud, créez un **pool d’identités de charge de travail** dans la section **IAM et administration**. Cela vous permet d’organiser et de gérer les identités externes.

Sélectionnez **Ajouter un fournisseur** pour créer un fournisseur d’identités. Cela configure une relation de confiance unidirectionnelle entre le fournisseur d’identités dans Google Cloud et le pool d’identités de charge de travail en indiquant les métadonnées pertinentes du fournisseur.

![Le bouton Ajouter un fournisseur est mis en surbrillance dans Google Cloud.](/help/connections/assets/home/select-add-provider.png)

Lorsque vous créez un fournisseur, vous devez indiquer les informations suivantes :

| Champ | Description |
| ----- | ----------- |
| Nom | Le nom du fournisseur du pool d’identités de charge de travail. |
| Identifiant | L’identifiant du fournisseur est généré automatiquement. |
| Identifiant de compte AWS | L’identifiant de compte AWS fourni précédemment. |
| Fournisseur activé | Valeur booléenne qui détermine si le fournisseur est activé ou désactivé. |
| Mappage des attributs | Les mappages correspondant aux rôles. Ces informations sont déjà présentes. |

Après avoir créé le fournisseur, vous devez créer une politique IAM pour permettre aux identités du pool d’identités de charge de travail d’emprunter l’identité du compte de service. Sélectionnez **Accorder l’accès** pour ouvrir la boîte de dialogue Accorder l’accès au compte de service.

Dans la boîte de dialogue, sélectionnez **Accorder l’accès à l’aide de l’emprunt d’identité du compte de service**. Dans la section **Sélectionner les entités**, vous devez créer vos mappages d’attributs.

Sélectionnez **aws_role** et ajoutez `arn:aws:sts::AWSAccountID:assumed-role/AWSRoleName` comme valeur, en remplaçant `AWSAccountID` et `AWSRoleName` par les valeurs fournies précédemment.

![La boîte de dialogue Accorder l’accès s’affiche.](/help/connections/assets/home/aws-role.png)

Après avoir accordé l’accès au compte de service, téléchargez la configuration de la bibliothèque cliente.

![L’emplacement où télécharger la configuration de la bibliothèque s’affiche.](/help/connections/assets/home/download-config.png)

Après avoir téléchargé la configuration de la bibliothèque cliente, vous pouvez maintenant configurer une connexion WIF avec la configuration d’audience fédérée.

### Prise en charge de la passerelle [!DNL Apigee] Google BigQuery {#apigee}

Vous pouvez utiliser [!DNL Apigee], la plateforme de gestion d’API native de Google Cloud, pour transférer vos appels API vers Google BigQuery via un proxy.

Vous devrez d’abord créer un proxy dans l’interface d’utilisation d’[!DNL Apigee]. Dans Google Cloud, accédez à **Apigee**, puis à **Développement de proxy**, **Proxies d’API** et **Créer** pour afficher le panneau **Créer un proxy**. Dans le panneau, vous pouvez indiquer les détails suivants :

![L’écran de création du proxy Apigee s’affiche.](/help/connections/assets/home/create-proxy-apigee.png)

| Détails | Description |
| ------- | ----------- |
| Modèle de proxy | Le type de proxy que vous souhaitez créer. Pour ce cas d’utilisation, vous devez sélectionner **Proxy inverse (le plus courant)**. |
| Nom du proxy | Le nom de votre proxy. Cette valeur peut **uniquement** contenir des caractères alphanumériques, des tirets (`-`) ou des traits de soulignement (`_`). |
| Chemin d’accès de base | Fragment d’URI qui affiche l’adresse de l’hôte de votre proxy d’API. Ce chemin d’accès de base dépend du nom du proxy et **doit** être unique. |
| Description | Une description facultative du proxy d’API. |
| Cible | L’URL (qui inclut HTTP ou HTTPS) du service backend appelé par le proxy d’API. |

Pour la composition d’audiences fédérées, créez une règle de point d’entrée de proxy pour **chaque** point d’entrée utilisé par le connecteur Google BigQuery, comme indiqué ci-dessous :

| Chemin d’accès de base | Point d’entrée cible | Description |
| --------- | --------------- | ----------- |
| `/bigquery` | `https://bigquery.googleapis.com/bigquery` | Point d’entrée principal de Google BigQuery. Ce point d’entrée est utilisé pour obtenir des données telles que des requêtes et des tables de liste. |
| `/token` | `https://oauth2.googleapis.com/token` | Ce point d’entrée est utilisé pour l’authentification du compte de service. |
| `/storage` | `https://storage.googleapis.com/storage` | Ce point d’entrée de stockage est utilisé pour supprimer les fichiers de chargement en masse temporaires. |
| `/upload` | `https://storage.googleapis.com/upload` | Ce point d’entrée de stockage est utilisé pour le chargement en masse de fichiers. |
| `/v1/token` | `https://sts.googleapis.com/v1/token` | Ce point d’entrée est utilisé pour le flux de fédération des identités liées à la charge de travail (WIF) afin d’obtenir le jeton. |
| `/v1/projects` | `https://iamcredentials.googleapis.com/v1/projects` | Ce point d’entrée est utilisé pour emprunter l’identité d’un compte de service dans le flux de fédération des identités liées à la charge de travail (WIF). |

Une fois que vous avez créé votre proxy, vous pouvez l’utiliser pour vous connecter à la composition d’audiences fédérées. Une fois le proxy déployé, vous trouverez l’URL complète de votre proxy sous **Noms d’hôte** après avoir sélectionné **Environnements**, puis **Groupes** dans la section **Admin**.
