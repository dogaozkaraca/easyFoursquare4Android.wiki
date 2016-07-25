there was a proposed solution to Logout, 
but it was missing one line, here is the complete method:

`public int logout(){`
 `try`
        `{`
            `SharedPreferences settings = context.getSharedPreferences(FoursquareConstants.SHARED_PREF_FILE, 0);`
            `SharedPreferences.Editor editor = settings.edit();`
            `editor.putString(FoursquareConstants.ACCESS_TOKEN, "");`
            `editor.putString(FoursquareConstants.USER_INFO, "");`
            `editor.commit();`

        `}`
        `catch(Exception ee)`
        `{`
            `return 1;`
        `}`
        `return 0;`
`}`