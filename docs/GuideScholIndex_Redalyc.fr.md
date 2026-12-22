# Redalyc

Service d'indexation de revues en accès ouvert diamant. Index de qualité et entrepôt de texte intégral. En tant que fournisseur de technologies, Redalyc accompagne les éditeurs dans leur transition numérique afin d'accroître leur maturité technique et leur pérennité. L'un des principaux aspects est, par exemple, l'adoption du format XML JATS, qui simplifie les procédures de soumission et d'intégration des articles dans le système d'indexation Redalyc. Grâce à JATS XML, Redalyc propose des services complémentaires, tels que la visualisation des indicateurs d'utilisation, l'accès aux données ouvertes liées et l'amélioration de la visibilité et de l'impact des revues et de leur contenu.

**Mis à jour :** *2026-12-20*


## DESCRIPTION DE L'INDEX
| Element | Description |
| :- | :- |
| Nom | Redalyc Scientific Information System |
| Site web | https://www.redalyc.org/ |
| Propriétaire | Universidad Autónoma del Estado de México |
| Type de propriétaire | Organisme de recherche public |
| Pays du propriétaire | Mexique |
| ROR du propriétaire | https://ror.org/0079gpv38 |
| Date de lancement | 2003 |
| Périmètre | Multidisciplinaire |
| Accès pour les utilisateurs | Gratuit |
| Accès pour les founisseurs de données | Gratuit (tous les services connexes fournis aux établissements d'enseignement supérieur, aux pays, aux auteurs et aux revues sont gratuits) |
| Nombres d'objets indexés | 1 745 revues, 835 000 articles |
| Documentation générale | FAQ : https://xmljatsredalyc.org/en/2020/03/04/frequent-questions-marcalyc/  |
| Documentation technique | Site web de XML JATS : https://xmljatsredalyc.org/  <br>Site web de Marcalyc : https://marcalyc.redalyc.org/  |

## SERVICE FOURNI
| Element | Description |
| :- | :- |
| Type de service | Index bibliographique avec sélection |
| Type de contenu | Revue, article |
| Langue du contenu | Aucune limitation |
| Provenance géographique du contenu | Aucune limitation |
| Niveau d'indexation des publications | Revue, article |
| Full text | Texte intégral disponible |
| Sources de l'index | Revues |
| Données collectées | Métadonnées et contenu des articles |
| Standards supportés | JATS, OAI-PMH (Dublin Core), SPARQL |
| Bibliodiversité | Tous les services proposés par Redalyc sont gratuits. L'accès à l'ensemble des revues et articles publiés par Redalyc est intégral et strict (accès diamant, accès immédiat, gratuité et sans but lucratif).<br><br>Redalyc et AmeliCA constituent une infrastructure à but non lucratif qui vise à promouvoir une communication scientifique inclusive et durable, non commerciale, dans le respect de la bibliodiversité, du multilinguisme et de la diversité culturelle. Elle contribue notamment à améliorer la visibilité des contenus produits par et pour les pays du Sud. |
| Services additionnels | Marcalyc (outil de balisage XML JATS) : https://marcalyc.redalyc.org/ <br><br>AmeliCA (Open Knowledge for Latin America and the Global South) : http://amelica.org/ <br><br>API Redalyc : http://api.redalyc.org/docs/#/ <br><br>Intranet des éditeurs DiamondOA : https://ximhai.redalyc.org/ <br><br>QUALITAAD (Auto-évaluation de la qualité pour les revues en libre accès Diamond) : https://ximhai.redalyc.org/#/pre-postulationRequest <br><br>AURA (Répertoire des politiques de dépôt et de réutilisation pour les revues Diamond OA) : https://aura.amelica.org/ <br><br>AmeliCA Learning (Formation et apprentissage en sciences ouvertes) : https://learning.amelica.org/ <br><br>Collections sémantiques Redalyc pour les objectifs de développement durable : http://sparql.amelica.org/knowledgebase/climateaction/datastore  |

## PROCESSUS D'INCLUSION
| Element | Description |
| :- | :- |
| Options d'inclusion | L'indexation sur Redalyc comprend deux étapes principales : la soumission et l'évaluation. <br>La procédure complète est décrite ici : https://www.redalyc.org/postulacion.oa?q=proceso <br>Elle est disponible en anglais ici : https://www.redalyc.org/redalyc/documentos/Proceso_de_Postulacion_Redalyc_2020_EN.pdf<br><br>Vous trouverez ci-dessous un résumé de la procédure :<br><br>Soumission :<br>Signature d'un Accord de bonne volonté<br>Remplissage du formulaire d'évaluation : https://ximhai.redalyc.org/#/pre-postulationRequest <br>Envoi des fichiers d'information<br><br>Évaluation :<br>L'évaluation repose sur trois types de critères détaillés ici : https://www.redalyc.org/postulacion.oa?q=criterios <br>Les sept critères de base sont obligatoires ; les instances d'évaluation évaluent ensuite les autres critères dans leur ensemble.<br>Pour que la soumission soit validée, il est impératif de fournir au moins un numéro formaté selon la norme XML JATS, soit par le biais des processus internes, soit à l'aide de l'outil Marcalyc développé par Redalyc. |
| Processus de collecte des données  | Métadonnées des revues collectées dès la soumission<br>Métadonnées de l'article, texte intégral |
| Formulaire pour les fournisseurs de données | https://ximhai.redalyc.org/#/pre-postulationRequest  |
| Informations de contact | Adresse de contact :<br>evaluacion@redalyc.org<br>editores@redalyc.org |

## CONDITIONS MINIMALES
| Element | Description |
| :- | :- |
| Critères éditoriaux | Politique d'accès ouvert immédiat sans embargo<br>Aucun frais de publication (APC)<br>Institution de publication scientifique à but non lucratif<br>Évaluation par les pairs<br>Revue publiée en ligne pendant au moins un an<br>Les articles doivent être publiés dans les délais impartis. |
| Formats de données | Un PDF ou un JATS XML est requis. Redalyc propose des lecteurs pour les formats ePUB, HTML et liseuses. |
| Standards de métadonnées | XML JATS, Dublin Core, SPARQL |
| Formats de métadonnées | XML JATS, OAI-PMH |
| Métadonnées minimales | En-tête :<br>Identifier : composé d'un préfixe suivi de l'identifiant Redalyc<br>datestamp : date de mise en ligne<br>setSpec : identifiant Redalyc de la revue<br><br>Métadonnées (éléments DublinCore) :<br>Title <br>Creator <br>Subject<br>Contributor<br>Publisher<br>Date<br>Type<br>Format<br>Identifier<br>Relations<br>Rights |

## CRITÈRES ADDITIONNELS
| Element | Description |
| :- | :- |
| Spécifications éditoriales facultatives | Neuf critères de qualité obligatoires seront évalués par Redalyc. <br>Au total, 59 critères sont évalués, comme indiqué ici : https://www.redalyc.org/postulacion.oa?q=criterios  |
| Métadonnées recommandées | La liste complète et les explications des critères de quantité hautement valorisés sont disponibles ici :<br>https://www.redalyc.org/postulacion.oa?q=criterios  |
| Métadonnées facultatives | Base de connaissances Redalyc&AmeliCA par SDG, par exemple : http://sparql.amelica.org/knowledgebase/climateaction/datastore  |
| Autres spécifications | néant |
| Spécifications SEO/UX | Parmi les critères les plus importants figurent les exigences en matière de référencement naturel (SEO) et d'expérience utilisateur (UX) : https://www.redalyc.org/postulacion.oa?q=criterios  |

## SOURCES DES INFORMATIONS
| Element | Description |
| :- | :- |
| Wikipedia | https://en.wikipedia.org/wiki/Redalyc |
| Page d'accueil de l'index | https://redalyc.org/home.oa |
| Page d'actualité de l'index | néant |