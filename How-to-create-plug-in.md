1. Your plug-in must be have main activity class with name **PluginActivity**. This activity called from Photo Tools.

2. Your plug-in must be have string resource **app_title**. This string was shown in the Photo Tools main menu for call your plug-in.

3. Your plug-in must be have in AndroidManifest special **intent-filter** for your **PluginActivity**.

In other case plug-in is a common android application.

Your can use [https://github.com/yankovskiy/PluginExample](PluginExample) for create your custom plug-in.

**Note:** Photo Tools does not automatically gets link to your plug-in in the Google Play. If you want publish link to your plug-in in Photo Tools please send email.