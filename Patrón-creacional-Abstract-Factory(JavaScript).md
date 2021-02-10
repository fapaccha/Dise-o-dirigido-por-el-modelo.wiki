## Abstract Factory(JavaScript)

Este patrón se le considera como super-factory, ya que de manera interna tiene dos o más Factory Method
Tomando en cuenta la siguiente imagen:
![IM1](https://miro.medium.com/max/700/1*oJxOZv6s6cyp4R38rufN3Q.png)

Podemos observar que tenemos una clase principal Vehicle y que tenemos 8 subclases (4 para carros, 4 para motos), para llegar al patrón de Abstract Factory, primero debemos usar el Factory Method:

![Im2](https://miro.medium.com/max/700/1*tdDg4rotUv5_4U38egApvw.png)

Lo que hacemos es crear un Factory para cada uno de los tipos MotorcycleFactory y CarFactory, donde cada uno de ellos va a hacer la instancia del objeto dependiendo de las propiedades que se le pasen; hasta aquí hemos cumplido con el patrón de Factory Method, ahora lo que vamos a hacer es crear un super-factory FactoryProvider, para que esté a su vez mande a llamar los factory MotorcycleFactory, CarFactory.

![im3](https://miro.medium.com/max/700/1*jcDjFQ00zzb-NKKtCJmtJQ.png)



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