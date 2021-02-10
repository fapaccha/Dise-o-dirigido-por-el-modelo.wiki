## Abstract Factory(JavaScript)

El patrón de fábrica abstracto proporciona una manera de encapsular un grupo de fábricas individuales que tienen un tema común sin especificar sus clases concretas. 
En uso normal, el software cliente crea una implementación concreta de la fábrica abstracta y luego usa la interfaz genérica de la fábrica para crear los objetos concretos que forman parte del tema. El cliente no sabe qué objetos concretos obtiene de cada una de estas fábricas internas, ya que utiliza únicamente las interfaces genéricas de sus productos. 
Este patrón separa los detalles de implementación de un conjunto de objetos de su uso general y se basa en la composición de objetos, ya que la creación de objetos se implementa en métodos expuestos en la interfaz de fábrica. 
```
1.	function Employee(name) {
2.	    this.name = name;
3.	 
4.	    this.say = function () {
5.	        log.add("I am employee " + name);
6.	    };
7.	}
8.	 
9.	function EmployeeFactory() {
10.	 
11.	    this.create = function(name) {
12.	        return new Employee(name);
13.	    };
14.	}
15.	 
16.	function Vendor(name) {
17.	    this.name = name;
18.	 
19.	    this.say = function () {
20.	        log.add("I am vendor " + name);
21.	    };
22.	}
23.	 
24.	function VendorFactory() {
25.	 
26.	    this.create = function(name) {
27.	        return new Vendor(name);
28.	    };
29.	}
30.	 
31.	// log helper
32.	var log = (function () {
33.	    var log = "";
34.	 
35.	    return {
36.	        add: function (msg) { log += msg + "\n"; },
37.	        show: function () { alert(log); log = ""; }
38.	    }
39.	})();
40.	 
41.	function run() {
42.	    var persons = [];
43.	    var employeeFactory = new EmployeeFactory();
44.	    var vendorFactory = new VendorFactory();
45.	 
46.	    persons.push(employeeFactory.create("Joan DiSilva"));
47.	    persons.push(employeeFactory.create("Tim O'Neill"));
48.	    persons.push(vendorFactory.create("Gerald Watson"));
49.	    persons.push(vendorFactory.create("Nicole McNight"));
50.	 
51.	    for (var i = 0, len = persons.length; i < len; i++) {
52.	        persons[i].say();
53.	    }
54.	 
55.	    log.show();
56.	}

```