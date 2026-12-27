# devkit-recipes-repo
DevKit recipe repository, centralized storage for DevKit recipes, security not guaranteed

# devkit-recipe-repo 格式规范

1. 所有的配方都要在文件夹里，配方所在的文件夹命名格式应该是`所有者@仓库名`。
2. 文件夹里只能有配方、配方所需的资产以及README.md说明文件，资产即用于辅助构建或初始化环境的脚本等文件的集合，资产必须是zip格式。
3. 配方要可以正常构建。
4. 开发环境，即帮你配置工具链而不构建或者配方模板只用将文件夹的命名改成`所有者$模板名`即可，模板里面必须有配方。
5. 供多个配方公用的资产放到资产文件夹，资产文件夹的命名格式是`所有者%资产名`，资产文件夹里资产的命名必须是`YYYY-MM-DD.zip`或者是`FileName-YYYY-MM-DD.zip`。

# devkit-recipe-repo Format Specification

1. All recipes must be placed in a folder. The folder name should follow the format of "Owner@Repository Name".
2. Only recipes, the assets required for the recipes, and a README.md documentation file can be in the folder. The assets are a collection of files used to assist in building or initializing the environment. The assets must be in zip format.
3. The recipe must be able to be built normally.
4. Development environment, which helps configure the toolchain without building or the recipe template only needs to change the folder naming to "Owner$Template Name". The template must contain a recipe.
5. Assets shared by multiple recipes are placed in an asset folder. The naming format of the asset folder is "Owner%Asset Name". The assets in the asset folder must be named either "YYYY-MM-DD.zip" or "FileName-YYYY-MM-DD.zip".

# 声明
我们并不会对配方做安全检查，强烈建议在构建前使用`devkit devlop 文件名.json`先配置好环境，然后认真检查源代码，最后使用`devkit build`构建

规则的最终解释权归仓库所有者所有，目前仓库持有者是Andy-177

在仓库内的所有配方以及资源如果没有特别声明统一使用MIT或CC-BY进行开放
