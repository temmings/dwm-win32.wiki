Welcome to the dwm-win32 wiki!


## sample config.h

```c
/* See LICENSE file for copyright and license details. */

/* appearance, colors are specified in the form 0x00bbggrr or with the RGB(r, g, b) macro */
#define normbordercolor 0x00cccccc
#define normbgcolor     0x00cccccc
#define normfgcolor     0x00000000
#define selbordercolor  0x00666666
#define selbgcolor      0x00666666
#define selfgcolor      0x00ffffff

static const unsigned int borderpx    = 2;        /* border pixel of windows */
static const unsigned int textmargin  = 5;        /* margin for the text displayed on the bar */
static bool showbar                   = true;     /* false means no bar */
static bool topbar                    = true;     /* false means bottom bar */
static bool showclock                 = true;     /* false means no clock */

/* tagging */
static const char tags[][MAXTAGLEN] = { "1", "2", "3", "4", "5", "6", "7", "8", "9" };
static unsigned int tagset[] = {1, 1}; /* after start, first tag is selected */

static Rule rules[] = {
	/* class                   title                      fixedTitle            tags mask     isfloating */
//	{ "MozillaUIWindowClass",  "- Mozilla Firefox",       "",                   1 << 8,       false },
	{ "ConsoleWindowClass",    "",                        "",                   0b000000000,  true  }, // cmd.exe
	{ "#32770",                "",                        "",                   0b111111111,  true  }, // Dialog
	{ "VirtualConsoleClass",   "",                        "",                   0b111111111,  true  }, // cmder
	{ "Chrome_WidgetWin_1",    "Slack",                   "Slack",              0b111111111,  true  }, // Slack notification
	{ "",                      "NotificationListView",    "",                   0b111111111,  true  }, // Slack notification
	{ "TAfxWForm",             "",                        "",                   0b000000011,  false }, // AFxW
	{ "Vim",                   "VIM",                     "",                   0b000000001,  false },
	{ "Chrome_WidgetWin_1",    " - Google Chrome",        "",                   0b000000001,  false },
	{ "Chrome_WidgetWin_1",    "Slack - ",                "",                   0b000000010,  false },
	{ "Chrome_WidgetWin_1",    " Mail",                   "",                   0b000000010,  false }, // Gmail
	{ "WindowsForms10",        "MySQL Workbench",         "",                   0b000000100,  false },
	{ "wndclass_desked_gsk",   "Microsoft SQL Server",    "",                   0b000000100,  false },
	{ "Chrome_WidgetWin_1",    "Trello External Window",  "",                   0b000001000,  false },
	{ "Chrome_WidgetWin_1",    "Google Sheets"   ,        "",                   0b000001000,  false },
	{ "WindowsForms10.Window.8.app.0.33c0d9d", "",        "",                   0b000010000,  true  }, // RD Tabs
	{ "iTunes",                "",                        "",                   0b000100000,  false },
	{ "TkTopLevel",            "",                        "",                   0b111111111,  true  }, // TkSQLite
};

/* layout(s) */
static float mfact      = 1.0 / 3; /* factor of master area size [0.05..0.95] */
static unsigned int mcount = 1; /* windows of master area [1,] */
static unsigned int nmcolumn = 2; /* columns of non-master area [1,] */

static Layout layouts[] = {
	/* symbol     arrange function */
	{ "[]=",      tile },    /* first entry is default */
	{ "><>",      NULL },    /* no layout function means floating behavior */
	{ "[M]",      monocle },
	{ "|=|",      htile},	 /* 'horizontal' tile */
};

/* key definitions */
// MOD_CONTROL, MOD_SHIFT, MOD_ALT, MOD_WIN
#define MODKEY 		(MOD_CONTROL | MOD_ALT)
#define TAGKEYS(KEY,TAG) \
	{ MOD_ALT,                       KEY,      view,           {.ui = 1 << TAG} }, \
	{ MOD_ALT|MOD_CONTROL,           KEY,      toggleview,     {.ui = 1 << TAG} }, \
	{ MOD_ALT|MOD_SHIFT,             KEY,      tag,            {.ui = 1 << TAG} }, \
	{ MOD_ALT|MOD_CONTROL|MOD_SHIFT, KEY,      toggletag,      {.ui = 1 << TAG} },

/* helper for spawning shell commands in the pre dwm-5.0 fashion */
#define SHCMD(cmd) { .v = (const char*[]){ "/bin/sh", "-c", cmd, NULL } }

/* commands */
static const char *termcmd[]  = { "cmd.exe", NULL };

static Key keys[] = {
	/* modifier                     key        function             argument */
	{ MODKEY|MOD_SHIFT,             VK_RETURN, spawn,               {.v = termcmd } },
	{ MODKEY,                       'B',       togglebar,           {0} },
	{ MODKEY,                       'J',       focusstack,          {.i = +1 } },
	{ MODKEY,                       'K',       focusstack,          {.i = -1 } },
	{ MOD_ALT,                      'H',       setmfact,            {.f = -0.03} },
	{ MOD_ALT,                      'L',       setmfact,            {.f = +0.03} },
	{ MOD_ALT|MOD_SHIFT,            'H',       setmcount,           {.i = +1} },
	{ MOD_ALT|MOD_SHIFT,            'L',       setmcount,           {.i = -1} },
	{ MOD_ALT|MOD_CONTROL,          'H',       setnmcolumn,         {.i = +1} },
	{ MOD_ALT|MOD_CONTROL,          'L',       setnmcolumn,         {.i = -1} },
	{ MODKEY,                       'I',       showclientclassname, {0} },
	{ MODKEY,                       VK_RETURN, zoom,                {0} },
	{ MODKEY|MOD_SHIFT,             'J',       movetonext,          {0} },
	{ MODKEY|MOD_SHIFT,             'K',       movetoprev,          {0} },
	{ MODKEY,                       VK_TAB,    view,                {0} },
	{ MODKEY|MOD_SHIFT,             'C',       killclient,          {0} },
	{ MODKEY,                       'T',       setlayout,           {.v = &layouts[0]} },
	{ MODKEY,                       'F',       setlayout,           {.v = &layouts[1]} },
	{ MODKEY,                       'M',       setlayout,           {.v = &layouts[2]} },
	{ MODKEY,                       'Y',       setlayout,           {.v = &layouts[3]} },
	{ MODKEY,                       VK_SPACE,  setlayout,           {0} },
	{ MODKEY|MOD_SHIFT,             VK_SPACE,  togglefloating,      {0} },
	{ MODKEY,                       'N',       toggleborder,        {0} },
	{ MODKEY,                       'E',       toggleexplorer,      {0} },
	{ MOD_ALT,                      '0',       view,                {.ui = ~0 } },
	{ MOD_ALT|MOD_SHIFT,            '0',       tag,                 {.ui = ~0 } },
	{ MODKEY,                       'C',       toggleclock,         {0} },
	TAGKEYS(                        '1',                            0)
	TAGKEYS(                        '2',                            1)
	TAGKEYS(                        '3',                            2)
	TAGKEYS(                        '4',                            3)
	TAGKEYS(                        '5',                            4)
	TAGKEYS(                        '6',                            5)
	TAGKEYS(                        '7',                            6)
	TAGKEYS(                        '8',                            7)
	TAGKEYS(                        '9',                            8)
	{ MODKEY,                       'Q',       quit,                {0} },
};


/* button definitions */
/* click can be a tag number (starting at 0), ClkLtSymbol, ClkStatusText or ClkWinTitle */
static Button buttons[] = {
	/* click                button event type     modifier keys    function        argument */
	{ ClkLtSymbol,          WM_LBUTTONDOWN,       0,               setlayout,      {0} },
	{ ClkLtSymbol,          WM_RBUTTONDOWN,       0,               setlayout,      {.v = &layouts[2]} },
	{ ClkWinTitle,          WM_MBUTTONDOWN,       0,               zoom,           {0} },
	{ ClkStatusText,        WM_MBUTTONDOWN,       0,               spawn,          {.v = termcmd } },
#if 0
	{ ClkClientWin,         WM_MBUTTONDOWN,       MODKEY,          togglefloating, {0} },
#endif
	{ ClkTagBar,            WM_LBUTTONDOWN,       VK_MENU,         tag,            {0} },
	{ ClkTagBar,            WM_RBUTTONDOWN,       VK_MENU,         toggletag,      {0} },
	{ ClkTagBar,            WM_LBUTTONDOWN,       0,               view,           {0} },
	{ ClkTagBar,            WM_RBUTTONDOWN,       0,               toggleview,     {0} },
};

static char clockfmt[] = "%Y/%m/%d(%a) %H:%M";
static int clock_intval = 15000;
```