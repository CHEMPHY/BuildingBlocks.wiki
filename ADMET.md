Software	Core components	Type	Coverage	Licensing	Description
2D, two-dimensional; 3D, three-dimensional; ADMET, absorption, distribution, metabolism, excretion and toxicity; ANN, artificial neural network; CLint, intrinsic clearance; CYP, cytochrome P450; DFT, density functional theory; GALAS, global, adjusted locally according to similarity; Ki, inhibition constant; Km, Michaelis constant; LB, ligand-based; logP, octanol–water partition coefficient; MIF, molecular interaction field; MLR, multiple linear regression; PLS, partial least squares; QSAR, quantitative structure–activity relationship; SB, structure-based; SMARTS, SMILES arbitrary target specification; SoM, site of metabolism; SVM, support vector machine; Vmax, velocity of enzyme-catalysed reaction at infinite concentration of substrate. Adapted with permission from Ref. 43, American Chemical Society. Supplemented with data from34, Wiley-VCH (revised and extended with additional software categories and products).
Predicting regioselectivity
MEXAlert125	Rules	LB, 2D	Phase II	Commercial	• Quick screening tool to identify metabolically unstable molecules
QikProp126	Rules	LB, 2D	~20 phase I reactions	Commercial	• Fast SMARTS pattern matcher for predicting SoMs for phase I reactions
MetaSite59	Molecular interaction fields + reactivity estimator	SB, 3D	Variety of CYPs	Commercial	• Uses MIFs derived from protein structures plus molecular orbital calculations to identify likely SoMs
P450 SoM Predictor127	Induced-fit docking + reactivity estimator	SB, 3D	CYP2C9, CYP2D6, CYP3A4	Commercial	• Induced fit docking approach in combination with a quantum chemical model
SMARTCyp128, 129	DFT-derived reaction energies	LB, 2D	CYP1A2, CYP2A6, CYP2B6, CYP2C8, CYP2C19, CYP2E1, CYP3A4	Free, open source	• Utilizes a set of pre-computed activation energies in combination with topological accessibility descriptors
• Also available as a free online service
StarDrop P450 Metabolism Prediction module130	Semi-empirical method	LB, 3D	CYP2C9, CYP2D6, CYP3A4	Commercial	• Combines quantum chemical analysis with a ligand-based model of CYP substrates to identify SoMs
• Takes into account calculated logP values
CypScore89	Surface electrostatics + semi-empirical method	LB, 3D	Individual CYP reactions	Free re-implementation available; requires commercial software components	• Collection of six MLR models to cover the major reaction types of CYPs
Metaprint2D48	Atom mapping; statistical model	LB, 2D	Phase I + II	Free, open source	• Derives likelihoods of metabolic transformation for atoms with a defined atomic environment by mining large biotransformation databases
• Also available as a free online service
ADMET Predictor Metabolism module131	ANN ensemble	LB, 2D	CYP1A2, CYP2A6, CYP2B6, CYP2C8, CYP2C19, CYP2C9, CYP2D6, CYP2E1, CYP3A4	Commercial	• Derives likelihoods of metabolic reactions using ANN ensembles on a large, curated data set
Percepta P450 Regioselectivity module132	PLS (GALAS)	LB, 2D	Human liver microsomal metabolism and CYP1A2, CYP2C9, CYP2C19, CYP2D6, CYP3A4	Commercial	• Global PLS-based QSAR model for calculating baseline regioselectivity; local corrections according to training data
• Predicts and ranks major reaction types
RS-WebPredictor133	MIRank (SVM)	LB, 2D	CYP1A2, CYP2A6, CYP2B6, CYP2C8, CYP2C9, CYP2C19, CYP2D6, CYP2E1, CYP3A4	Free	• Array of pre-trained SVM models using topological descriptors and SMARTCyp reactivities for predicting SoMs
• Intuitive web service
FAME91	Random forest	LB, 2D	Phase I + II	Free for academic use	• Set of random forest models for predicting phase I and II metabolism in different species
• Trained on drugs, drug-like molecules, endogenous metabolites and natural products
Predicting metabolites
MetabolExpert134	Knowledge-based system	LB, 2D	Phase I + II	Commercial	• Knowledge base containing rules and lists of substructures that inhibit or promote the reaction
• Uses logP for filtering metabolites that are likely to be directly excreted
• Predicts pathways in animals, plants or through photodegradation
Meta-PC135	Knowledge-based system	LB, 3D	Phase I + II	Commercial	• Uses a large biotransformation dictionary
• Analyses metabolite stability using quantum mechanical calculations and predicts pathways in mammals, through aerobic and anaerobic biodegradation
Meteor Nexus21	Knowledge-based system	LB, 2D	Phase I + II	Commercial	• Utilizes a collection of knowledge-based biotransformation rules defined using a dedicated structure representation language
• User-accessible knowledge base to aid the decision-making process
• Considers calculated logP values for predictions
• Latest version includes SMARTCyp
MetaDrug136	Knowledge-based system	LB, 2D	Phase I + II	Commercial	• Derived from a large knowledge base (MetaBase)
• Generates metabolites from a dictionary of 160 rules
• Predicted metabolites are rank-ordered and can be directly assessed regarding their pharmacological potential and toxicity
TIMES137	Knowledge-based system	LB, 2D	Phase I + II	Commercial	• Utilizes a biotransformation library and a heuristic algorithm to generate metabolic maps
• Dedicated models for skin metabolism, rat in vitro (S9) and in vivo metabolism
SyGMa22	Knowledge-based system	LB, 2D	Phase I + II	Available to academia	• Predicts structures of likely metabolites based on rules derived from statistical analysis of several thousand biotransformations
• Assigns probability scores to each metabolite
EAWAG-BBD Pathway Prediction System138	Knowledge-based system	LB, 2D	Phase I + II	Free	• Rule-based system specialized in microbial catabolic metabolism of environmental pollutants
• Classification of metabolites with respect to their likelihood. Intuitive web service
JChem Metabolizer139	Knowledge-based system	LB, 2D	Phase I (can be extended to phase II)	Commercial	• Enumerates all possible metabolites of a given compound
• Prognosis on metabolic pathways, major metabolites and metabolic stability
• Species-specific predictions of metabolites
Metaprint2D-React web server48	Atom mapping; statistical model	LB, 2D	Phase I + II	Free	• Generates structures of likely metabolites based on the MetaPrint2D data mining approach (using SMIRKS patterns)
• Intuitive web service
MetaSite59	Molecular interaction fields	SB, 3D	CYPs	Commercial	• Produces a comprehensive set of metabolites from a collection of metabolic reactions
• Calculates exact mass and relative retention times
• Generated metabolites can be used for automated metabolite identification in Mass-MetaSite
Predicting interactions of drugs with metabolizing enzymes
Percepta P450 Specificity module132	PLS (GALAS)	LB, 2D	CYP1A2, CYP2D6, CYP2C9, CYP2C19, CYP3A4	Commercial	• Collection of CYP models for predicting inhibitors and substrates
• Based on same training data and modelling technique as the Percepta regioselectivity predictor (see above)
• Reports reliability measure for individual predictions
Percepta Microsomal Stability module132	Random forest	LB, 2D	Human liver microsomal metabolism	Commercial	• Random forest model for classifying small molecules as metabolically 'stable', 'unstable' or 'undefined'
isoCyp140	SVM	LB, 3D	CYP2C9, CYP2D6, CYP3A4	Commercial	• Classification model based on 2D descriptors
• Works under the assumption that any input molecule is a substrate of one of the three isoforms
MetaDrug substrate models136	Recursive partitioning	LB, 2D	CYP1A2, CYP2B6, CYP2D6, CYP3A4	Commercial	• Collection of models for identifying substrates and inhibitors of important CYPs
• Uses recursive partitioning in combination with atom-centred fragment descriptors
• Fully integrated into the MetaDrug pharmacology platform (web interface)
MetaDrug inhibitor models136	Recursive partitioning	LB, 2D	CYP1A2, CYP2C19, CYP2C9, CYP2D6, CYP3A4	Commercial	 
MetaPred web server141	SVM	LB, 3D	CYP1A2, CYP2C9, CYP2C19, CYP2D6, CYP3A4	Free	• SVM model for predicting CYPs metabolizing drug-like molecules
ADMET Predictor Metabolism module131 for substrates	ANN ensemble	LB, 2D	CYP1A2, CYP2A6, CYP2B6, CYP2C8, CYP2C9, CYP2C19, CYP2D6, CYP2E1, CYP3A4	Commercial	• Predictor based on large curated data set
• Covers the most important CYPs and includes a dedicated model for predicting inhibitors of human liver microsomes
• Predicts Km and Vmax values for hydroxylation reactions and CLint resulting from the action of five CYPs
ADMET Predictor Metabolism module131 for inhibitors	ANN ensemble	LB, 2D	Human liver microsomes and CYP1A2, CYP2C19, CYP2C9, CYP2D6 and CYP3A4	Commercial	 
WhichCyp142 web server	SVM	LB, 2D	CYP1A2, CYP2C9, CYP2C19, CYP2D6, CYP3A4	Free	• Web service for predicting the selectivity of CYP inhibitors using SVM models derived from high-throughput screening data
• Uses molecular signatures143 as descriptors
VirtualToxLab144	Docking + QSAR	LB + SB, 3D	CYP1A2, CYP2A13, CYP2C9, CYP2D6, CYP3A4	Free version available	• Uses flexible docking in combination with a multi-dimensional QSAR approach to predict ligand interaction with 16 proteins, including CYP1A2, CYP2A13, CYP2C9, CYP2D6 and CYP3A4
ADMEWORKS Predictor145	MLR	LB, 2D, 3D	CYP3A4 inhibitors
• CYP2D and CYP3A4 substrates	Commercial	• Collection of MLR-based QSAR models for the prediction of Ki values for CYP3A4 inhibition and Km values for CYP2D and CYP3A4
• Classification model for CYP3A4 inhibitors
Predicting toxicological effects of metabolites
DEREK Nexus21	Knowledge-based system	LB, 2D	Broad range of toxicological endpoints	Commercial	• Predicts toxicological profiles by evaluating evidence for and against a broad collection of end points
• Literature look-up functionality for examination of data underlying a prediction
HazardExpert146	Knowledge-based system	LB, 2D	7 different toxicity classes	Commercial	• Identifies toxic molecules based on fragments
• Also calculates bioavailability, accumulation, and other parameters
VirtualToxLab144	Docking + QSAR	LB + SB, 3D	16 target proteins	Free version available	• Docking and QSAR hybrid approach for predicting activity on hERG, hormonal receptors, drug-metabolizing enzymes and their modulators
MetaDrug136	Recursive partitioning	LB, 2D	70 models for compound toxicity, ADMET and therapeutic activity	Commercial	• Systems pharmacology platform built on data from MetaBase
• Predicts mechanism of action, toxicity, and off-target effects
Leadscope toxicity models147	Partial logistic regression	LB, 2D	8 sets of models for a broad range of toxicological end points	Commercial	• Collection of models for adverse cardiological, hepatobiliary and urinary tract effects, as well as developmental, genetic, neurotoxic and reproductive toxicity and carcinogenicity
CASE Ultra & modules148	QSAR hybrid approach	LB, 2D	Collection of models covering a wide range of toxicological and pharmacological measures	Commercial	• Uses a fragment-based approach and continuous parameters for modelling toxicity
ToxTree149	Decision tree	LB, 2D	17 modules for predicting toxicological and metabolic properties	Free, open source	• Free software for predicting various toxicological properties
• Modular design, allowing the flexible extension of the software (plug-ins)
• Graphical user interface for building new decision trees
TOPKAT150	Linear regression (different types)	LB, 2D	14 toxicity measures	Commercial	• Predicts toxicity measures in a variety of in vitro assays and animal models
Percepta Toxicity modules132	PLS (GALAS)	LB, 2D	7 models for a variety of toxicity measures	Commercial	• Prediction of acute toxicity, aquatic toxicity, endocrine disruption, genotoxicity, hERG channel inhibition, irritation and health effects
ADMET Predictor131	ANN ensemble	LB, 2D, 3D	19 models for a variety of toxicity and environmental fate measures	Commercial	• Prediction of endocrine disruption, hERG channel inhibition, skin sensitization, phospholipidosis, and so on
TIMES137	Collection of QSAR models	LB, 2D	15 models for a variety of toxicity end points	Commercial	• Collection of models for evaluating the toxicity of metabolites, including skin sensitization, acute oral toxicity, phototoxicity, various end points related to endocrine disruption and cancerogenicity
SYMMETRY151	Collection of QSAR models	LB	>80 models for a variety of toxicity end points	Commercial	• Collection of models for preclinical and clinical predictive toxicology