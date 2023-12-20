### Inspección, certificación y consultoría
Lo primero de todo se deben de revisar todos los requisitos con el cliente y ver que es lo que quiere para el trabajo que le tenemos que realizar.
En nuestro caso estas son las funciones que quiere nuestro cliente que se desarrollen en el software que debemos entregarle (ordenadas de mayor importancia a menor relevancia):
- **Dar de alta un título (RF1)**: Si no hay ningún título registrado, no se podría realizar ninguna de las demás acciones que se piden en la actividad, por ello este es el requisito funcional con mayor peso de cara al desarrollo del producto software.
- **Actualizar o dar de baja un título (RF2)**: Debe implementarse después de dar de alta un título porque si no hay un título creado no podremos actualizar o dar de baja este. Para poder hacer las pruebas pertinentes en el servidor, debemos tener disponible esta función junto a la de mayor prioridad.
- **Dar de alta un ejemplar (RF3)**: Para desarrollar el resto de las funciones (obviando las dos anteriores) es necesario poder dar de alta un ejemplar. Por ello, se le asigna esta prioridad.
- **Dar de baja un ejemplar (RF4)**: Iría detrás de dar de alta un ejemplar ya que, si no hay ningún ejemplar registrado, no se podría dar de baja. Es necesario para realizar las pruebas pertinentes de la función anterior, al igual que la segunda función descrita en esta lista.
- **Hacer un préstamo (RF5)**: Esto va justo después de cualquier modificación de títulos o ejemplares porque, para poder tomar prestado un libro, necesitamos el título del libro más la cantidad de ejemplares que tenemos disponibles.
- **Hacer una devolución (RF6)**: Este requisito va justo detrás de hacer un préstamo ya que, para poder devolver un libro, debe haber sido previamente prestado.
- **Aplicar una penalización (RF7)**: Las penalizaciones a un cliente se aplican cuando este no devuelve un ejemplar de un libro a tiempo (pasado el periodo de préstamo), por lo tanto, este requisito depende del préstamo de un libro y de la devolución de este ejemplar.
- **Reservar un ejemplar (RF8)**: Este requisito se produciría si nos están pidiendo un libro del cual tenemos todos los ejemplares prestados. En este caso, debemos conocer toda la información proporcionada por las funciones anteriores (los títulos disponibles, los ejemplares, etc.).
- **Borrar las reservas (RF9)**: Para poder realizar la acción de borrar una o varias reservas, antes de ello, debemos de tener creadas las reservas de los distintos ejemplares. Por ello esta función se posiciona justo a continuación de Reservar un ejemplar.

Para poder conseguir esto se ha realizado una reunión con el cliente en la cual nos indicó todo lo que necesitaba en el software, y posteriormente se realizó otra reunión en la cual se expuso lo que se llevaba del software para ver si nuestro cliente lo veía bien, quería realizar algún cambio o anotación o algo.  
Cuando el software estaba terminado realizamos las pruebas de certificación pertinentes para asegurarnos que todo estaba tal cual lo quería el cliente y para asegurarnos también nosotros que todo funcionaba perfectamente para así poder darlo al cliente sin ningún tipo de error ni problema.  
Aun así, tendríamos contacto con el cliente durante un periodo de tiempo para ver si tuviese algún tipo de error durante el principio del uso del software que nosotros no nos hubiésemos dado cuenta de ello, o por si fuese necesario algún cambio o actualización.

   
### Análisis de impacto y coste-beneficio
Para poder realizar el análisis de impacto y de costes/beneficio vamos a ver las aplicaciones utilizadas para el desarrollo de nuestro proyecto y cuáles podrían ser otras alternativas que podrían haber sido utilizadas en vez de haber usado estas:
Las aplicaciones elegidas a utilizar para la realización, testing y mantenimiento de nuestro software son las siguientes:
-	GitHub Projects: Por medio de esta plataforma nuestra empresa ha compartido el código para que sus integrantes encargados de la codificación pudiesen trabajar con un mismo código y a la vez poder, todos y cada uno de ellos, subir sus partes de código para que el resto pueda trabajar con ello. Además, es de ayuda para la organización del proyecto ya que, todos los Sprints han sido organizados y marcados en esta plataforma y toda la documentación necesaria para nuestro proyecto software también se encuentra recogida en esta plataforma.
-	Java (Eclipse): Es el lenguaje de codificación utilizado para la realización de nuestro software, toda la codificación que no es de las interfaces está realizada con este lenguaje.
-	Maven: Es la herramienta de gestión utilizada por nuestra empresa para poder ayudarnos con la parte de codificación en Java (la parte de codificación realizada en Eclipse). Nos ayudó con la gestión de dependencias, generación de informes, etc.
-	Derby: Es el sistema de gestión de base de datos utilizado por nuestra empresa para poder así implementar nuestra base de datos junto con Java.
-	Sonar: Esta ha sido la plataforma utilizada para poder medir la calidad de nuestro código y de nuestro software a medida que iba avanzando nuestro proyecto y que íbamos sumando codificación a este.
-	HTML: Este es el lenguaje utilizado para la realización de la parte de diseño de nuestro software, es decir, todas las interfaces visuales que podemos ver en nuestro software han sido realizadas con este lenguaje de código.
-	JPA (Java Persistence API): Esto nos ofrece una API de Java que nos ayuda a mapear los objetos utilizados en nuestro código a entidades que van a ser usadas en una base de datos.  

Otras alternativas para todas y cada una de ellas que podrían haber sido utilizadas pero al final no se usaron ya que nos podría traer alguna desventaja o porque no podría ser usadas son las siguientes:
-	Para una alternativa de GitHub Projects: podría ser Trello o GitLab.
-	Para una alternativa de Java (Eclipse): podría ser NetBeans.
-	Para una alternativa de Maven: podría ser Gradle o Ant.
-	Para una alternativa de Derby: podría ser MySQL o, incluso, otra opción podría ser Oracle DataBase
-	Para una alternativa de Sonar: otra opción a utilizar podría ser ESLint ya que este puede ser utilizado en Java también.
-	Para una alternativa de JPA: otra opción podría ser EclipseLink.    

Además también estuvimos mirando distintas opciones de hacer nuestro código cambiando clases, entidades, controladores, etc y al final decidimos hacerlo asi. Algunos cambios que realizamos fue, por ejemplo, que en el controller PrestamoReservaController, que en un principio pensamos en hacer dos controllers distintos de manera separada pero, después de ver las características que tienen, y ver que se podían poner en conjunto, decidimos que era mejor ponerlo en conjunto y hacerlo un único controller.  
Lo que nos han dado de pago por todos los servicios ofrecidos y todo especificado sería lo siguiente:
-	Para la parte de Planificación del Proyecto y gestión de este: 200.000€
-	Para la parte de Codificación: 200.000€
-	Para la parte de Gestión de Configuración del proyecto: 300.000€ 
-	Para la Generación de Calidad del proyecto: 400.000€
-	Por último para la Gestión de Mantenimiento del proyecto: 100.000€
-	Todo esto haría un total de 1.400.000€.  

Ahora vamos a explicar las horas que han sido utilizadas para cada una de las partes de nuestro proyecto (para cada una de las iteraciones) para ver así, la relación de horas con el dinero que va a ser entregado (si todo está perfecto):
-	Para la entrega al cliente intermedia, en la cual el cliente nos proporcionaba un feedback sobre cómo veía el software, si necesitaba cambios en algo o si quería añadir algo, se nos daba (si todo estaba perfecto) 440.000€, los cuales estaban definidos en la realización de la planificación y gestión, la codificación, gestión de configuración, de calidad y de mantenimiento de nuestro proyecto desde la función planificada como la It0 () hasta la It5 (), en los cuales esto se desarrolla así:  
•	It0: 30.000€.
•	It1: 85.000€.
•	It2: 75.000€.
•	It3: 70.000€.
•	It4: 80.000€.
•	It5: 100.000€.  
-	Desde esta entrega intermedia al cliente hasta la finalización del plazo que nos proporcionó el cliente para poder terminar el proyecto (día 20 de diciembre del 2023), se han realizado algunas modificaciones indicadas por el cliente a estas funciones ya codificadas y, además, se realizaron el resto de iteraciones necesarias para el funcionamiento correcto de nuestro software, lo cual se reparte en:  
•	It6: 110.000€.
•	It7: 100.000€.
•	It8: 90.000€.
•	It9: 90.000€.
•	It10: 170.000€.
•	Mantenimiento final del software: 200.000€.
•	Testing final: 200.000€.
-	Por lo tanto en esta segunda y última entrega tenemos un total de: 960.000€, en solo esta 2º entrega.

-	Al realizar la suma de la 1º y la 2º entrega se haría el total de 1.400.000€.

  ### Revisión de la documentación
  Debe adaptarse la diferente documentación producida para el proyecto a la situación actual del sistema. Los documentos que se deben ir actualizando en todo momento son:
* Registro de Sprintbacklog: como es lógico pensar, debe irse registrando cualquier cambio y novedad en el sprintbacklog.
* Diseño de pruebas: Pues existe una posible necesidad de modificar las pruebas y el código con la finalidad de mejorar nuestro sistema.
* Seguimiento de calidad de software: Si se implementan nuevos requisitos, ya sean funcionales o no funcionales a lo largo del mantenimiento del sistema por la aparición de una nueva necesidad, debe reflejarse también en la documentación que registra estas funciones.
* CMP: La adición de nuevas herramientas a lo largo del mantenimiento nos obliga a señalizarlo en el CMP del proyecto.
* Planificación del proyecto: Se debe modificar los períodos y la compensación económica asociada al desarrollo de cada función (o iteración). A pesar de esto, se pretende utilizar este documento a modo de registro de la situación inicial en cuanto a planificación del proyecto para compararla a la situación actual, reflejándose una obvia variación en los períodos establecidos y en el esfuerzo estimado.
* Requisitos, análisis y diseño de cada función: Si alguna de las funciones ha sido implementada de manera totalmente distinta a la especificada inicialmente, debe reflejarse también.
* Documentación del usuario: Es necesario actualizar la documentación proporcionada por el usuario, pues se ha realizado una implementación más asequible y óptima a la requerida inicialmente por el cliente (cabiendo resaltar también que este no tiene la obligación de conocer el ámbito de la ingeniería y que es común que se produzcan este tipo de problemas).

### Pruebas de aceptación
El cliente se encargará de comprobar si los cambios realizados en el software a lo largo de la etapa de mantenimiento se adecúan a sus necesidades, junto al equipo desarrollador de Lorem Software. 

### Comprensión del cambio
En caso de producirse algún fallo o alguna parte conflictiva a la hora de realizar un análisis con Sonar, debemos analizar el código y las indicaciones proporcionadas por este software para descubrir dónde está el problema, por qué estamos teniendo ese problema y, sobre todo, cómo mejorarlo. 

### Diseño del cambio
Si fuese a producirse algún cambio, es muy importante primero realizar diseños y análisis sobre qué impacto tendrá en el sistema, paso previo a implementarlo.

### Codificación y pruebas unitarias: 
Usando la herramienta Sonar, se han diseñado test para cada una de las entidades (Usuario, Título, Ejemplar, Autor, Reserva...) y de los controladores (PrestamoReservaController, TituloController, AutorController, EjemplarController...) de nuestro sistema con el fin de medir el nivel de funcionamiento que tienen.
Un ejemplo de una de las pruebas realizadas es:
```bash
<title>UsuarioTest xref</title>
<link type="text/css" rel="stylesheet" href="../../../../stylesheet.css" />
</head>
<body>
<div id="overview"><a href="../../../../../testapidocs/Lorem_Software/Library_Maintenance_System/business/entity/UsuarioTest.html">View Javadoc</a></div><pre>
<a class="jxr_linenumber" name="L1" href="#L1">1</a>   <strong class="jxr_keyword">package</strong> Lorem_Software.Library_Maintenance_System.business.entity;
<a class="jxr_linenumber" name="L2" href="#L2">2</a>   
<a class="jxr_linenumber" name="L3" href="#L3">3</a>   <strong class="jxr_keyword">import</strong> <strong class="jxr_keyword">static</strong> org.junit.Assert.assertNotEquals;
<a class="jxr_linenumber" name="L4" href="#L4">4</a>   <strong class="jxr_keyword">import</strong> <strong class="jxr_keyword">static</strong> org.junit.jupiter.api.Assertions.assertEquals;
<a class="jxr_linenumber" name="L5" href="#L5">5</a>   
<a class="jxr_linenumber" name="L6" href="#L6">6</a>   <strong class="jxr_keyword">import</strong> java.time.LocalDate;
<a class="jxr_linenumber" name="L7" href="#L7">7</a>   <strong class="jxr_keyword">import</strong> java.util.HashSet;
<a class="jxr_linenumber" name="L8" href="#L8">8</a>   <strong class="jxr_keyword">import</strong> java.util.Set;
<a class="jxr_linenumber" name="L9" href="#L9">9</a>   
<a class="jxr_linenumber" name="L10" href="#L10">10</a>  <strong class="jxr_keyword">import</strong> org.junit.jupiter.api.AfterAll;
<a class="jxr_linenumber" name="L11" href="#L11">11</a>  <strong class="jxr_keyword">import</strong> org.junit.jupiter.api.AfterEach;
<a class="jxr_linenumber" name="L12" href="#L12">12</a>  <strong class="jxr_keyword">import</strong> org.junit.jupiter.api.BeforeAll;
<a class="jxr_linenumber" name="L13" href="#L13">13</a>  <strong class="jxr_keyword">import</strong> org.junit.jupiter.api.BeforeEach;
<a class="jxr_linenumber" name="L14" href="#L14">14</a>  <strong class="jxr_keyword">import</strong> org.junit.jupiter.api.Test;
<a class="jxr_linenumber" name="L15" href="#L15">15</a>  
<a class="jxr_linenumber" name="L16" href="#L16">16</a>  <strong class="jxr_keyword">class</strong> <a name="UsuarioTest" href="../../../../Lorem_Software/Library_Maintenance_System/business/entity/UsuarioTest.html#UsuarioTest">UsuarioTest</a> {
<a class="jxr_linenumber" name="L17" href="#L17">17</a>  	
<a class="jxr_linenumber" name="L18" href="#L18">18</a>  	<strong class="jxr_keyword">private</strong> <strong class="jxr_keyword">static</strong> Usuario usuario;
<a class="jxr_linenumber" name="L19" href="#L19">19</a>  	<strong class="jxr_keyword">private</strong> <strong class="jxr_keyword">static</strong> Set&lt;Reserva&gt; reservas = <strong class="jxr_keyword">new</strong> HashSet&lt;&gt;();
<a class="jxr_linenumber" name="L20" href="#L20">20</a>  	<strong class="jxr_keyword">private</strong> <strong class="jxr_keyword">static</strong> Set&lt;Prestamo&gt; prestamos = <strong class="jxr_keyword">new</strong> HashSet&lt;&gt;();
<a class="jxr_linenumber" name="L21" href="#L21">21</a>  
<a class="jxr_linenumber" name="L22" href="#L22">22</a>  	@BeforeAll
<a class="jxr_linenumber" name="L23" href="#L23">23</a>  	<strong class="jxr_keyword">static</strong> <strong class="jxr_keyword">void</strong> setUpBeforeClass() <strong class="jxr_keyword">throws</strong> Exception {
<a class="jxr_linenumber" name="L24" href="#L24">24</a>  	}
<a class="jxr_linenumber" name="L25" href="#L25">25</a>  
<a class="jxr_linenumber" name="L26" href="#L26">26</a>  	@AfterAll
<a class="jxr_linenumber" name="L27" href="#L27">27</a>  	<strong class="jxr_keyword">static</strong> <strong class="jxr_keyword">void</strong> tearDownAfterClass() <strong class="jxr_keyword">throws</strong> Exception {
<a class="jxr_linenumber" name="L28" href="#L28">28</a>  	}
<a class="jxr_linenumber" name="L29" href="#L29">29</a>  
<a class="jxr_linenumber" name="L30" href="#L30">30</a>  	@BeforeEach
<a class="jxr_linenumber" name="L31" href="#L31">31</a>  	<strong class="jxr_keyword">void</strong> setUp() <strong class="jxr_keyword">throws</strong> Exception {
<a class="jxr_linenumber" name="L32" href="#L32">32</a>  		usuario = <strong class="jxr_keyword">new</strong> Usuario();
<a class="jxr_linenumber" name="L33" href="#L33">33</a>  		Prestamo prestamo = <strong class="jxr_keyword">new</strong> Prestamo();
<a class="jxr_linenumber" name="L34" href="#L34">34</a>  		Prestamo prestamo1 = <strong class="jxr_keyword">new</strong> Prestamo();
<a class="jxr_linenumber" name="L35" href="#L35">35</a>  		
<a class="jxr_linenumber" name="L36" href="#L36">36</a>  		prestamo1.setIdPrestamo((<strong class="jxr_keyword">long</strong>) 624875);
<a class="jxr_linenumber" name="L37" href="#L37">37</a>  		prestamo1.setFechaInicio(LocalDate.parse(<span class="jxr_string">"2023-10-15"</span>));
<a class="jxr_linenumber" name="L38" href="#L38">38</a>  		prestamo1.setFechaFin(LocalDate.parse(<span class="jxr_string">"2023-11-15"</span>));
<a class="jxr_linenumber" name="L39" href="#L39">39</a>  		prestamo1.setActivo(<strong class="jxr_keyword">true</strong>);
<a class="jxr_linenumber" name="L40" href="#L40">40</a>  		prestamo1.setUser(usuario);
<a class="jxr_linenumber" name="L41" href="#L41">41</a>  		
<a class="jxr_linenumber" name="L42" href="#L42">42</a>  		prestamo.setIdPrestamo((<strong class="jxr_keyword">long</strong>) 40805);
<a class="jxr_linenumber" name="L43" href="#L43">43</a>  		prestamo.setActivo(<strong class="jxr_keyword">true</strong>);
<a class="jxr_linenumber" name="L44" href="#L44">44</a>  		prestamo.setFechaInicio(LocalDate.parse(<span class="jxr_string">"2023-09-23"</span>));
<a class="jxr_linenumber" name="L45" href="#L45">45</a>  		prestamo.setFechaFin(LocalDate.parse(<span class="jxr_string">"2023-10-23"</span>));
<a class="jxr_linenumber" name="L46" href="#L46">46</a>  		prestamo.setUser(usuario);
<a class="jxr_linenumber" name="L47" href="#L47">47</a>  		prestamos.add(prestamo);
<a class="jxr_linenumber" name="L48" href="#L48">48</a>  		prestamos.add(prestamo1);
<a class="jxr_linenumber" name="L49" href="#L49">49</a>  		
<a class="jxr_linenumber" name="L50" href="#L50">50</a>  		usuario.setIdUsuario((<strong class="jxr_keyword">long</strong>) 43855);
<a class="jxr_linenumber" name="L51" href="#L51">51</a>  		usuario.setNombre(<span class="jxr_string">"Luis"</span>);
<a class="jxr_linenumber" name="L52" href="#L52">52</a>  		usuario.setApellidos(<span class="jxr_string">"Jiménez"</span>);
<a class="jxr_linenumber" name="L53" href="#L53">53</a>  		usuario.setFechaFinPenalizacion(LocalDate.parse(<span class="jxr_string">"2023-12-17"</span>));
<a class="jxr_linenumber" name="L54" href="#L54">54</a>  		usuario.setPrestamos(prestamos);
<a class="jxr_linenumber" name="L55" href="#L55">55</a>  		usuario.setReservas(reservas);
<a class="jxr_linenumber" name="L56" href="#L56">56</a>  	}
<a class="jxr_linenumber" name="L57" href="#L57">57</a>  
<a class="jxr_linenumber" name="L58" href="#L58">58</a>  	@AfterEach
<a class="jxr_linenumber" name="L59" href="#L59">59</a>  	<strong class="jxr_keyword">void</strong> tearDown() <strong class="jxr_keyword">throws</strong> Exception {
<a class="jxr_linenumber" name="L60" href="#L60">60</a>  	}
<a class="jxr_linenumber" name="L61" href="#L61">61</a>  
<a class="jxr_linenumber" name="L62" href="#L62">62</a>  	@Test
<a class="jxr_linenumber" name="L63" href="#L63">63</a>  	<strong class="jxr_keyword">void</strong> testUsuario() {
<a class="jxr_linenumber" name="L64" href="#L64">64</a>  		Usuario newusr = <strong class="jxr_keyword">new</strong> Usuario();
<a class="jxr_linenumber" name="L65" href="#L65">65</a>  		newusr.setIdUsuario((<strong class="jxr_keyword">long</strong>) 43855);
<a class="jxr_linenumber" name="L66" href="#L66">66</a>  		newusr.setNombre(<span class="jxr_string">"Luis"</span>);
<a class="jxr_linenumber" name="L67" href="#L67">67</a>  		newusr.setApellidos(<span class="jxr_string">"Jiménez"</span>);
<a class="jxr_linenumber" name="L68" href="#L68">68</a>  		newusr.setFechaFinPenalizacion(LocalDate.parse(<span class="jxr_string">"2023-12-17"</span>));
<a class="jxr_linenumber" name="L69" href="#L69">69</a>  		newusr.setPrestamos(prestamos);
<a class="jxr_linenumber" name="L70" href="#L70">70</a>  		newusr.setReservas(reservas);
<a class="jxr_linenumber" name="L71" href="#L71">71</a>  		
<a class="jxr_linenumber" name="L72" href="#L72">72</a>  		assertEquals(newusr.getApellidos(),usuario.getApellidos());
<a class="jxr_linenumber" name="L73" href="#L73">73</a>  		assertEquals(newusr.getFechaFinPenalizacion(),usuario.getFechaFinPenalizacion());
<a class="jxr_linenumber" name="L74" href="#L74">74</a>  		assertEquals(newusr.getIdUsuario(),usuario.getIdUsuario());
<a class="jxr_linenumber" name="L75" href="#L75">75</a>  		assertEquals(newusr.getNombre(),usuario.getNombre());
<a class="jxr_linenumber" name="L76" href="#L76">76</a>  		assertEquals(newusr.getPrestamos(),prestamos);
<a class="jxr_linenumber" name="L77" href="#L77">77</a>  		assertEquals(newusr.getReservas(),usuario.getReservas());
<a class="jxr_linenumber" name="L78" href="#L78">78</a>  	}
<a class="jxr_linenumber" name="L79" href="#L79">79</a>  
<a class="jxr_linenumber" name="L80" href="#L80">80</a>  	@Test
<a class="jxr_linenumber" name="L81" href="#L81">81</a>  	<strong class="jxr_keyword">void</strong> testGetIdUsuario() {
<a class="jxr_linenumber" name="L82" href="#L82">82</a>  		assertEquals(usuario.getIdUsuario(),(<strong class="jxr_keyword">long</strong>) 43855);
<a class="jxr_linenumber" name="L83" href="#L83">83</a>  	}
<a class="jxr_linenumber" name="L84" href="#L84">84</a>  
<a class="jxr_linenumber" name="L85" href="#L85">85</a>  	@Test
<a class="jxr_linenumber" name="L86" href="#L86">86</a>  	<strong class="jxr_keyword">void</strong> testSetIdUsuario() {
<a class="jxr_linenumber" name="L87" href="#L87">87</a>  		usuario.setIdUsuario((<strong class="jxr_keyword">long</strong>) 341);
<a class="jxr_linenumber" name="L88" href="#L88">88</a>  		assertNotEquals(usuario.getIdUsuario(),(<strong class="jxr_keyword">long</strong>) 43855);
<a class="jxr_linenumber" name="L89" href="#L89">89</a>  		assertEquals(usuario.getIdUsuario(),(<strong class="jxr_keyword">long</strong>) 341);
<a class="jxr_linenumber" name="L90" href="#L90">90</a>  	}
<a class="jxr_linenumber" name="L91" href="#L91">91</a>  
<a class="jxr_linenumber" name="L92" href="#L92">92</a>  	@Test
<a class="jxr_linenumber" name="L93" href="#L93">93</a>  	<strong class="jxr_keyword">void</strong> testGetNombre() {
<a class="jxr_linenumber" name="L94" href="#L94">94</a>  		assertEquals(<span class="jxr_string">"Luis"</span>, usuario.getNombre());
<a class="jxr_linenumber" name="L95" href="#L95">95</a>  	}
<a class="jxr_linenumber" name="L96" href="#L96">96</a>  
<a class="jxr_linenumber" name="L97" href="#L97">97</a>  	@Test
<a class="jxr_linenumber" name="L98" href="#L98">98</a>  	<strong class="jxr_keyword">void</strong> testSetNombre() {
<a class="jxr_linenumber" name="L99" href="#L99">99</a>  		usuario.setNombre(<span class="jxr_string">"Luisillo"</span>);
<a class="jxr_linenumber" name="L100" href="#L100">100</a> 		assertNotEquals(usuario.getNombre(),<span class="jxr_string">"Luis"</span>);
<a class="jxr_linenumber" name="L101" href="#L101">101</a> 		assertEquals(<span class="jxr_string">"Luisillo"</span>,usuario.getNombre());
<a class="jxr_linenumber" name="L102" href="#L102">102</a> 	}
<a class="jxr_linenumber" name="L103" href="#L103">103</a> 
<a class="jxr_linenumber" name="L104" href="#L104">104</a> 	@Test
<a class="jxr_linenumber" name="L105" href="#L105">105</a> 	<strong class="jxr_keyword">void</strong> testGetApellidos() {
<a class="jxr_linenumber" name="L106" href="#L106">106</a> 		assertEquals(<span class="jxr_string">"Jiménez"</span>,usuario.getApellidos());
<a class="jxr_linenumber" name="L107" href="#L107">107</a> 	}
<a class="jxr_linenumber" name="L108" href="#L108">108</a> 
<a class="jxr_linenumber" name="L109" href="#L109">109</a> 	@Test
<a class="jxr_linenumber" name="L110" href="#L110">110</a> 	<strong class="jxr_keyword">void</strong> testSetApellidos() {
<a class="jxr_linenumber" name="L111" href="#L111">111</a> 		usuario.setApellidos(<span class="jxr_string">"Ximenez"</span>);
<a class="jxr_linenumber" name="L112" href="#L112">112</a> 		assertNotEquals(usuario.getApellidos(),<span class="jxr_string">"Jiménez"</span>);
<a class="jxr_linenumber" name="L113" href="#L113">113</a> 		assertEquals(<span class="jxr_string">"Ximenez"</span>,usuario.getApellidos());
<a class="jxr_linenumber" name="L114" href="#L114">114</a> 	}
<a class="jxr_linenumber" name="L115" href="#L115">115</a> 
<a class="jxr_linenumber" name="L116" href="#L116">116</a> 	@Test
<a class="jxr_linenumber" name="L117" href="#L117">117</a> 	<strong class="jxr_keyword">void</strong> testGetFechaFinPenalizacion() {
<a class="jxr_linenumber" name="L118" href="#L118">118</a> 		assertEquals(usuario.getFechaFinPenalizacion(),LocalDate.parse(<span class="jxr_string">"2023-12-17"</span>));
<a class="jxr_linenumber" name="L119" href="#L119">119</a> 	}
<a class="jxr_linenumber" name="L120" href="#L120">120</a> 
<a class="jxr_linenumber" name="L121" href="#L121">121</a> 	@Test
<a class="jxr_linenumber" name="L122" href="#L122">122</a> 	<strong class="jxr_keyword">void</strong> testSetFechaFinPenalizacion() {
<a class="jxr_linenumber" name="L123" href="#L123">123</a> 		usuario.setFechaFinPenalizacion(LocalDate.parse(<span class="jxr_string">"2024-12-17"</span>));
<a class="jxr_linenumber" name="L124" href="#L124">124</a> 		assertNotEquals(usuario.getFechaFinPenalizacion(),LocalDate.parse(<span class="jxr_string">"2023-12-17"</span>));
<a class="jxr_linenumber" name="L125" href="#L125">125</a> 		assertEquals(usuario.getFechaFinPenalizacion(),LocalDate.parse(<span class="jxr_string">"2024-12-17"</span>));
<a class="jxr_linenumber" name="L126" href="#L126">126</a> 	}
<a class="jxr_linenumber" name="L127" href="#L127">127</a> 
<a class="jxr_linenumber" name="L128" href="#L128">128</a> 	@Test
<a class="jxr_linenumber" name="L129" href="#L129">129</a> 	<strong class="jxr_keyword">void</strong> testGetPrestamos() {
<a class="jxr_linenumber" name="L130" href="#L130">130</a> 		assertEquals(usuario.getPrestamos(),prestamos);
<a class="jxr_linenumber" name="L131" href="#L131">131</a> 	}
<a class="jxr_linenumber" name="L132" href="#L132">132</a> 
<a class="jxr_linenumber" name="L133" href="#L133">133</a> 	@Test
<a class="jxr_linenumber" name="L134" href="#L134">134</a> 	<strong class="jxr_keyword">void</strong> testSetPrestamos() {
<a class="jxr_linenumber" name="L135" href="#L135">135</a> 		Set&lt;Prestamo&gt; prestamos2 = <strong class="jxr_keyword">new</strong> HashSet&lt;&gt;();
<a class="jxr_linenumber" name="L136" href="#L136">136</a> 		usuario.setPrestamos(prestamos2);
<a class="jxr_linenumber" name="L137" href="#L137">137</a> 		assertNotEquals(usuario.getPrestamos(),prestamos);
<a class="jxr_linenumber" name="L138" href="#L138">138</a> 		assertEquals(usuario.getPrestamos(),prestamos2);
<a class="jxr_linenumber" name="L139" href="#L139">139</a> 		
<a class="jxr_linenumber" name="L140" href="#L140">140</a> 	}
<a class="jxr_linenumber" name="L141" href="#L141">141</a> 
<a class="jxr_linenumber" name="L142" href="#L142">142</a> 	@Test
<a class="jxr_linenumber" name="L143" href="#L143">143</a> 	<strong class="jxr_keyword">void</strong> testGetReservas() {
<a class="jxr_linenumber" name="L144" href="#L144">144</a> 		assertEquals(usuario.getReservas(),reservas);
<a class="jxr_linenumber" name="L145" href="#L145">145</a> 	}
<a class="jxr_linenumber" name="L146" href="#L146">146</a> 
<a class="jxr_linenumber" name="L147" href="#L147">147</a> 	@Test
<a class="jxr_linenumber" name="L148" href="#L148">148</a> 	<strong class="jxr_keyword">void</strong> testSetReservas() {
<a class="jxr_linenumber" name="L149" href="#L149">149</a> 		Set&lt;Reserva&gt; reservas2 = <strong class="jxr_keyword">new</strong> HashSet&lt;&gt;();
<a class="jxr_linenumber" name="L150" href="#L150">150</a> 		Reserva reserva2 = <strong class="jxr_keyword">new</strong> Reserva();
<a class="jxr_linenumber" name="L151" href="#L151">151</a> 		reserva2.setIdReserva((<strong class="jxr_keyword">long</strong>) 43855);
<a class="jxr_linenumber" name="L152" href="#L152">152</a> 		reserva2.setFechaReserva(LocalDate.parse(<span class="jxr_string">"2023-11-26"</span>));
<a class="jxr_linenumber" name="L153" href="#L153">153</a> 		reserva2.setUser(usuario);
<a class="jxr_linenumber" name="L154" href="#L154">154</a> 		reservas2.add(reserva2);
<a class="jxr_linenumber" name="L155" href="#L155">155</a> 		usuario.setReservas(reservas2);
<a class="jxr_linenumber" name="L156" href="#L156">156</a> 		assertNotEquals(usuario.getReservas(),reservas);
<a class="jxr_linenumber" name="L157" href="#L157">157</a> 		assertEquals(usuario.getReservas(),reservas2);
<a class="jxr_linenumber" name="L158" href="#L158">158</a> 	}
<a class="jxr_linenumber" name="L159" href="#L159">159</a> 
<a class="jxr_linenumber" name="L160" href="#L160">160</a> }
</pre>
<hr/>
<div id="footer">Copyright &#169; 2023. All rights reserved.</div>
</body>
</html>
```
A medida que se hace algún cambio, será necesario implementar adicionalmente otro tipo de pruebas específicas para comprobar que ese cambio es válido y óptimo, y supone una mejora para el programa.
Por ejemplo, para solucionar un fallo de cobertura, se ha modificado uno de los html (particularmente el de Ejemplar), por lo que es necesario crear una nueva prueba o reutilizar la anterior para comprobar su funcionamiento e interacción con EjemplarController, y así con todos los elementos a modificar.


### Pruebas de Integración
Las partes modificadas deben ser probadas en conjunto con aquellas que no han sido modificadas y someterse a una revisión exhaustiva para asegurarse de que no hay conflictos. 