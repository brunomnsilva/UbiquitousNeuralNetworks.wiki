## Contents

1. <a href="#binaries">Getting binaries</a>
2. <a href="#hello-world">Hello World</a>
3. <a href="#cloning">Cloning the repository</a>

<a name="binaries" />

## Getting binaries

Binaries and dependency information for Maven, Gradle and others can be found at [http://search.maven.org](https://central.sonatype.com/search?q=g%3Acom.brunomnsilva++a%3Aneuralnetworks&smo=true).

Example for Maven:

```xml
<dependency>
    <groupId>com.brunomnsilva</groupId>
    <artifactId>neuralnetworks</artifactId>
    <version>x.y.z</version>
</dependency>
```

You need Java 9 or later.

<a name="hello-world" />

## Hello World

The simplest use of Ubiquitous Neural Networks is to instantiate a neural network model and to simply visualize it:

```java
public static void main(String[] args) {

    SelfOrganizingMap som = new BasicSOM(10, 20, 3);

    ComponentPlaneVisualizationPanel cpViz = SelfOrganizingMapVisualizationFactory.createComponentPlane(som, 0, "v1");

    GenericWindow window = GenericWindow.horizontalLayout("Component Plane", new ExportSVGWrapperPanel(cpViz));
    window.exitOnClose();
    window.setVisible(true);

}
```

In this example a new self-organizing map is instantiated and the first component of its prototypes is visualized. We also *wrap* this visualization in a `ExportSVGWrapperPanel`, so we can export the resulting visualization. The resulting visualization looks something like this: 

![HelloWorld](https://github.com/brunomnsilva/UbiquitousNeuralNetworks/assets/16222114/89ee4c26-a68b-4b8e-901a-f1e72e9172e5)

:bulb: the results will vary between executions, given the random initialization of prototypes. 

<a name="cloning" />

## Cloning the repository

The repository includes two main modules: the `neuralnetworks` module (the library) and the `neuralnetworks-examples` modules, which contains the usage examples provided in this Wiki (among others).

The repository can be cloned through any IDE that supports Git, or manually:

```console
$ git clone https://github.com/brunomnsilva/UbiquitousNeuralNetworks.git
$ cd UbiquitousNeuralNetworks/
```

:1st_place_medal: My personal IDE of choice for Java is IntelliJ IDEA from JetBrains.

From here you are welcome to tinker with the examples, create others and even contribute to this project! :smile: 

