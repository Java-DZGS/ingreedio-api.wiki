Are you a backend developer frequently facing checkstyle errors during commits? This guide will show you how to configure IntelliJ IDEA to automatically correct many of these errors using the _CheckStyle-IDEA_ plugin.

## How to Configure IntelliJ for Checkstyle Automation
### Step 1: Install _CheckStyle-IDEA_ plugin
Install the plugin from the IntelliJ plugin marketplace to integrate Checkstyle into your IDE.

![Plugin install](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/80558ba2-4191-46b0-85de-f6daafee908e)

### Step 2: Configure the Plugin with Your Checkstyle Configuration
Navigate to `Settings -> Tools -> Checkstyle`. Click the plus (+) icon in `Configuration file` section and select `Use a local Checkstyle file`. Locate your configuration file at `PROJECT_DIR/config/checkstyle/checkstyle.xml`. Enable the configuration by checking the box next to the newly added file.

![Checkstyle setting window](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/9ebe1a75-7590-47dd-aeac-1cc72437a64c)

### Step 3: Set Up IntelliJ Code Style to Match Checkstyle
Access `Settings -> Editor -> Code Style`. Click the gear icon (⚙️) next to `Scheme`, then select `Import Scheme -> Checkstyle Configuration`.

![Code Style settings window](https://github.com/Java-DZGS/ingreedio-api/assets/12480678/c32610eb-9150-499e-944c-10a7213ac525)

## Utilizing the Configuration
During development, regularly use `Code -> Reformat Code` and `Code -> Optimize Imports` from the IntelliJ IDEA menu. These features will automatically adjust your code to meet most of the Checkstyle rules. Manual adjustments might still be necessary for some specific cases.
