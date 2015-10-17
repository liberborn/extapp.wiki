***
**Question #1. How about dependency search feature?**

**Q:** Please, add dependency search feature. It's necessary to create a custom extjs build. Now it can build only user-namespace scripts (without manual namespace mappings) and I doesn't see a possibility to build an application with library from ext, sencha-core and, for example, ext-charts package sources. Or I missed something?

**A:** It was the main reason to create Extapp. It counts on any dependencies you indicate in configuration file including Ext, Sencha libraries etc. That concept was one of the main ideas of this tool.

For example you can exclude global class "Ext" but include "Ext.util" and vise versa.

    /**
     * Include/exclude Ext classes
     *
     */
    extClasses : {
        'Ext' : false, // default : exclude Ext classes
        'Ext.util' : true
    }

Also you can redefine paths if needed. For example "Ext" class may be loaded from one location and its child "Ext.util" from another.

    paths : {
        'Ext' : '/ext/src', // path to ExtJS sources
        'Ext.util' : '/custom/folder/util' // redefined class path
    },

P.S. I'm sorry for late response (totally missed wiki pages on this project).

***

...

***
