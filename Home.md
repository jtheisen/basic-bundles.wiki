# Getting Started

Welcome to Basic Bundles!

If you are using ASP.NET 3 or 4 with either WebForms or MVC, use the NuGet package and follow the rest of the instructions. 

For ASP.NET Core, I don't have a guide yet and you can't use the NuGet release, but you can just take the one and only file of the sources, put it in you solution and provide appropriate configuration in the `Configuration.Install` call (see the guide for classic ASP.NET for more information).

## NuGet Packages

```
Install-Package IronStone.Web.BasicBundles
```

## Bundle Configuration

Create a file named `BundleConfig.cs` in your App_Start with the following template:

```
using IronStone.Web.BasicBundles;

namespace MyApp
{
    public class BundleConfig
    {
        public static class Css
        {
            public static readonly Resource bootstrap = Configuration.AddCss("~/Content/bootstrap(.min).css");
            public static readonly Resource bootstrapModal = Configuration.AddCss("~/Content/bootstrap-modal.css", bootstrap);
            public static readonly Resource jqueryUi = Configuration.AddCss("~/Content/jquery-ui(.min).css");

            public static Requestable DefaultRequirements = Configuration.AddBundle("~/bundles/styles",
                bootstrap, jqueryUi);
        }

        public static class Js
        {
            public static readonly Resource jquery = Configuration.AddJs("~/Scripts/jquery.js");
            public static readonly Resource jqueryUi = Configuration.AddJs("~/Scripts/jquery-ui(.min).js", jquery);
            public static readonly Resource bootstrap = Configuration.AddJs("~/Scripts/bootstrap(.min).js", jquery);

            public static Requestable DefaultRequirements = Configuration.AddBundle("~/bundles/scripts",
                jquery, bootstrap);
        }

        public static Requirable DefaultRequirements = Configuration.AddGroup(
            Css.DefaultRequirements, Js.DefaultRequirements
            );
    }
}
```

Change the namespace and the file and bundle definitions accordingly.

## Emitting the tags in layouts and master pages.

For MVC, go to your `_Layout.cshtml` or `_Layout.vbhtml` and insert the following tag emmitting statements in the html `head` element:

```
   @Html.Raw(IronStone.Web.BasicBundles.WebResources.RenderStylesheets())

   @Html.Raw(IronStone.Web.BasicBundles.WebResources.RenderScripts())
```

Alternatively, you can also emit the scripts at the end of the `body` element.

## Startup

Basic Bundles need an initialization on startup. The following block is suited for both MVC and WebForms and can live in `Global.asax`'s `Application_Start` or in Owin's `OwinStartup`, in case you use that:

```
IronStone.Web.BasicBundles.Configuration.Install(
        load: vp => File.ReadAllText(HttpContext.Current.Server.MapPath(vp)),
        toAbsolute: VirtualPathUtility.ToAbsolute,
        toAppRelative: VirtualPathUtility.ToAppRelative,
        requestStore: IronStone.Web.BasicBundles.RequestStore.Create(() => HttpContext.Current.Items),
        getMode: () => IronStone.Web.BasicBundles.RenderMode.Bundled,
        getFlavor: () => IronStone.Web.BasicBundles.ResourceFlavor.Minified,
        bundleConfigurationType: typeof(BundleConfig)
);
```

All configuration errors your make in your `BundleConfig` with come at you as exceptions from that line.

If don't need actual bundling, but only use BasicBundles for versioning, that's all the configuration you need. If, however, BasicBundles needs to serve the actual bundles then the handling of such requests must be installed.

The easiest way is to use Owin. If you don't already have an `OwinStartup` class, get the NuGet packages:

```
Install-Package Microsoft.Owin.Host.SystemWeb
```

and use the following template for your `OwinStartup` class:

```
using Microsoft.Owin;
using Owin;
using System.IO;
using System.Web;

[assembly: OwinStartup(typeof(BasicBundles.SampleMvc5.OwinStartup))]

namespace MyApp
{
    public class OwinStartup
    {
        public void Configuration(IAppBuilder app)
        {
            app.Use((context, next) =>
                IronStone.Web.BasicBundles.Configuration.Repository.ServeOwin(c => next())(context.Environment)
            );
        }
    }
}
```

If you already have one, insert the single statement in your existing `Configuration` body there.

That line serves actual bundles - all other static files are served the usual way by IIS.

## Requiring resources and bundles

All that's left to do now is to require the bundles or resources you need from your views or pages.

You can do that by referencing the `Requirable` objects you defined in your `BundleConfig.cs`:

```
    BundleConfig.MyRequirable.Require();
```
