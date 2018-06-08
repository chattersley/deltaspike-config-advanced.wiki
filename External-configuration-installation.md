The external configuration allows for internal property files to be overridden by a referenced external file.

To use the external configuration.

Add the dependency in Maven

```xml
<dependency>
    <groupId>com.bearingsoftware.deltaspike.advancedconfig</groupId>
    <artifactId>deltaspike-config-advanced-external</artifactId>
    <version>0.1.0</version>
</dependency>
```

...or in Gradle using `compile "com.bearingsoftware.deltaspike.advancedconfig:deltaspike-config-advanced-external:0.1.0"`.

Then create a `ConfigSourceProvider` by extending `com.bearingsoftware.deltaspike.config.ExternalFileConfigSourceProvider`. An example is provided as follows:

```java
package my.app;

import javax.enterprise.context.ApplicationScoped;

import com.bearingsoftware.deltaspike.config.ExternalFileConfigSourceProvider;

/**
 * Application configuration source provide.
 */
@ApplicationScoped
public class ApplicationExternalFileConfigSourceProvider extends ExternalFileConfigSourceProvider {

  /** Prefix. */
  private static final String PREFIX = "app";

  /** Property file name. */
  private static final String PROPERTY_FILE = "app.properties";

  /** Configuration folder key. */
  private static final String CONFIGURATION_FOLDER_KEY = "test.properties.folder";

  /**
   * {@inheritDoc}.
   */
  @Override
  public String getPrefix() {
    return PREFIX;
  }

  /**
   * {@inheritDoc}.
   */
  @Override
  public String getConfigurationFolderKey() {
    return CONFIGURATION_FOLDER_KEY;
  }

  /**
   * {@inheritDoc}.
   */
  @Override
  public String getPropertyFile() {
    return PROPERTY_FILE;
  }
}
```

The class then needs to be referenced to include it in the CDI context. Create a file within your project in the file `/META-INF/services/org.apache.deltaspike.core.spi.config.ConfigSourceProvider` containing the name of your class to register it, for example `my.app.ApplicationExternalFileConfigSourceProvider`.

The external file is found through providing the location of the external folder as a system property when Java starts. An example is `-Dmy.values.properties.folder=/opt/my-application-properties`.

The default set of properties is provided in the resources folder in the file `app.properties`, another properties file is then included in `/opt/my-application-properties/app.properties` which overrides the values **only** if provided.

A property can then be addressed using the prefix specified in the provider. In the example `app` is given. To address a property with a given key of `important.url` the following snippet can be used.

```java
  /** The important URL. */
  @Inject
  @ConfigProperty(name = "$app{important.url}")
  private String importantUrl;
```

A working example can be found in the projects tests.