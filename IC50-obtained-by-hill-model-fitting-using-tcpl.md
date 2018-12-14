# Ontology IRIs needed

For:

* [IC50](https://bioportal.bioontology.org/ontologies/ENM/?p=classes&conceptid=http%3A%2F%2Fwww.bioassayontology.org%2Fbao%23BAO_0000190) (in ENM, from BAO)
* hill model fitting (Hill equation in BAO; [added](https://github.com/enanomapper/ontologies/commit/0db49bb13cb8200ee023fc5c262450cf452059cc))
* tcpl (too specific, won't do)

# Combined class

## Class Axiom

* SubclassOf (not equivalent to, since we are not including the information about TCPL) ic50 AND 'has curve fit specification' some 'Hill equation'
* SubclassOf http://www.bioassayontology.org/bao#BAO_0000190 AND ( http://www.bioassayontology.org/bao#BAO_0000335 SOME http://www.bioassayontology.org/bao#BAO_0000190 )

# Further reading

* [eNanoMapper RDF](https://github.com/egonw/enmrdf)