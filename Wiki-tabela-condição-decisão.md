Tabela casos de testes: 

| D | Condição | Situação para true	| Situação para false |
|---|----------|------------------------|---------------------|
|71|	this == o|	this == o|	this != o|
|74|	o == null |	o == null |o != null |
|74|	getClass() != o.getClass()|	getClass() != o.getClass()|	getClass() == o.getClass()|
|80|	enabled != that.enabled   |	enabled != that.enabled	  | enabled == that.enabled |