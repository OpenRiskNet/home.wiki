# Ontology IRIs needed

For:

* IC50 (from ENM)
* hill model fitting (Hill equation in BAO)
* tcpl (too specific, won't do)

# Combined class

## Class Axiom

* SubclassOf (not equivalent to, since we are not including the information about TCPL) ic50 AND 'has curve fit specification' some 'Hill equation'
* SubclassOf http://www.bioassayontology.org/bao#BAO_0000190 AND ( http://www.bioassayontology.org/bao#BAO_0000335 SOME http://www.bioassayontology.org/bao#BAO_0000190 )

# Further reading

* [eNanoMapper RDF](https://github.com/egonw/enmrdf)