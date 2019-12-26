<!doctype html>
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, minimum-scale=1" />

    <title>libagfs API documentation</title>
    <meta name="description" content="" />

  <link href='http://fonts.googleapis.com/css?family=Source+Sans+Pro:400,300' rel='stylesheet' type='text/css'>
  
  <style type="text/css">
  
* {
  box-sizing: border-box;
}
/*! normalize.css v1.1.1 | MIT License | git.io/normalize */

/* ==========================================================================
   HTML5 display definitions
   ========================================================================== */

/**
 * Correct `block` display not defined in IE 6/7/8/9 and Firefox 3.
 */

article,
aside,
details,
figcaption,
figure,
footer,
header,
hgroup,
main,
nav,
section,
summary {
    display: block;
}

/**
 * Correct `inline-block` display not defined in IE 6/7/8/9 and Firefox 3.
 */

audio,
canvas,
video {
    display: inline-block;
    *display: inline;
    *zoom: 1;
}

/**
 * Prevent modern browsers from displaying `audio` without controls.
 * Remove excess height in iOS 5 devices.
 */

audio:not([controls]) {
    display: none;
    height: 0;
}

/**
 * Address styling not present in IE 7/8/9, Firefox 3, and Safari 4.
 * Known issue: no IE 6 support.
 */

[hidden] {
    display: none;
}

/* ==========================================================================
   Base
   ========================================================================== */

/**
 * 1. Prevent system color scheme's background color being used in Firefox, IE,
 *    and Opera.
 * 2. Prevent system color scheme's text color being used in Firefox, IE, and
 *    Opera.
 * 3. Correct text resizing oddly in IE 6/7 when body `font-size` is set using
 *    `em` units.
 * 4. Prevent iOS text size adjust after orientation change, without disabling
 *    user zoom.
 */

html {
    background: #fff; /* 1 */
    color: #000; /* 2 */
    font-size: 100%; /* 3 */
    -webkit-text-size-adjust: 100%; /* 4 */
    -ms-text-size-adjust: 100%; /* 4 */
}

/**
 * Address `font-family` inconsistency between `textarea` and other form
 * elements.
 */

html,
button,
input,
select,
textarea {
    font-family: sans-serif;
}

/**
 * Address margins handled incorrectly in IE 6/7.
 */

body {
    margin: 0;
}

/* ==========================================================================
   Links
   ========================================================================== */

/**
 * Address `outline` inconsistency between Chrome and other browsers.
 */

a:focus {
    outline: thin dotted;
}

/**
 * Improve readability when focused and also mouse hovered in all browsers.
 */

a:active,
a:hover {
    outline: 0;
}

/* ==========================================================================
   Typography
   ========================================================================== */

/**
 * Address font sizes and margins set differently in IE 6/7.
 * Address font sizes within `section` and `article` in Firefox 4+, Safari 5,
 * and Chrome.
 */

h1 {
    font-size: 2em;
    margin: 0.67em 0;
}

h2 {
    font-size: 1.5em;
    margin: 0.83em 0;
}

h3 {
    font-size: 1.17em;
    margin: 1em 0;
}

h4 {
    font-size: 1em;
    margin: 1.33em 0;
}

h5 {
    font-size: 0.83em;
    margin: 1.67em 0;
}

h6 {
    font-size: 0.67em;
    margin: 2.33em 0;
}

/**
 * Address styling not present in IE 7/8/9, Safari 5, and Chrome.
 */

abbr[title] {
    border-bottom: 1px dotted;
}

/**
 * Address style set to `bolder` in Firefox 3+, Safari 4/5, and Chrome.
 */

b,
strong {
    font-weight: bold;
}

blockquote {
    margin: 1em 40px;
}

/**
 * Address styling not present in Safari 5 and Chrome.
 */

dfn {
    font-style: italic;
}

/**
 * Address differences between Firefox and other browsers.
 * Known issue: no IE 6/7 normalization.
 */

hr {
    -moz-box-sizing: content-box;
    box-sizing: content-box;
    height: 0;
}

/**
 * Address styling not present in IE 6/7/8/9.
 */

mark {
    background: #ff0;
    color: #000;
}

/**
 * Address margins set differently in IE 6/7.
 */

p,
pre {
    margin: 1em 0;
}

/**
 * Correct font family set oddly in IE 6, Safari 4/5, and Chrome.
 */

code,
kbd,
pre,
samp {
    font-family: monospace, serif;
    _font-family: 'courier new', monospace;
    font-size: 1em;
}

/**
 * Improve readability of pre-formatted text in all browsers.
 */

pre {
    white-space: pre;
    white-space: pre-wrap;
    word-wrap: break-word;
}

/**
 * Address CSS quotes not supported in IE 6/7.
 */

q {
    quotes: none;
}

/**
 * Address `quotes` property not supported in Safari 4.
 */

q:before,
q:after {
    content: '';
    content: none;
}

/**
 * Address inconsistent and variable font size in all browsers.
 */

small {
    font-size: 80%;
}

/**
 * Prevent `sub` and `sup` affecting `line-height` in all browsers.
 */

sub,
sup {
    font-size: 75%;
    line-height: 0;
    position: relative;
    vertical-align: baseline;
}

sup {
    top: -0.5em;
}

sub {
    bottom: -0.25em;
}

/* ==========================================================================
   Lists
   ========================================================================== */

/**
 * Address margins set differently in IE 6/7.
 */

dl,
menu,
ol,
ul {
    margin: 1em 0;
}

dd {
    margin: 0 0 0 40px;
}

/**
 * Address paddings set differently in IE 6/7.
 */

menu,
ol,
ul {
    padding: 0 0 0 40px;
}

/**
 * Correct list images handled incorrectly in IE 7.
 */

nav ul,
nav ol {
    list-style: none;
    list-style-image: none;
}

/* ==========================================================================
   Embedded content
   ========================================================================== */

/**
 * 1. Remove border when inside `a` element in IE 6/7/8/9 and Firefox 3.
 * 2. Improve image quality when scaled in IE 7.
 */

img {
    border: 0; /* 1 */
    -ms-interpolation-mode: bicubic; /* 2 */
}

/**
 * Correct overflow displayed oddly in IE 9.
 */

svg:not(:root) {
    overflow: hidden;
}

/* ==========================================================================
   Figures
   ========================================================================== */

/**
 * Address margin not present in IE 6/7/8/9, Safari 5, and Opera 11.
 */

figure {
    margin: 0;
}

/* ==========================================================================
   Forms
   ========================================================================== */

/**
 * Correct margin displayed oddly in IE 6/7.
 */

form {
    margin: 0;
}

/**
 * Define consistent border, margin, and padding.
 */

fieldset {
    border: 1px solid #c0c0c0;
    margin: 0 2px;
    padding: 0.35em 0.625em 0.75em;
}

/**
 * 1. Correct color not being inherited in IE 6/7/8/9.
 * 2. Correct text not wrapping in Firefox 3.
 * 3. Correct alignment displayed oddly in IE 6/7.
 */

legend {
    border: 0; /* 1 */
    padding: 0;
    white-space: normal; /* 2 */
    *margin-left: -7px; /* 3 */
}

/**
 * 1. Correct font size not being inherited in all browsers.
 * 2. Address margins set differently in IE 6/7, Firefox 3+, Safari 5,
 *    and Chrome.
 * 3. Improve appearance and consistency in all browsers.
 */

button,
input,
select,
textarea {
    font-size: 100%; /* 1 */
    margin: 0; /* 2 */
    vertical-align: baseline; /* 3 */
    *vertical-align: middle; /* 3 */
}

/**
 * Address Firefox 3+ setting `line-height` on `input` using `!important` in
 * the UA stylesheet.
 */

button,
input {
    line-height: normal;
}

/**
 * Address inconsistent `text-transform` inheritance for `button` and `select`.
 * All other form control elements do not inherit `text-transform` values.
 * Correct `button` style inheritance in Chrome, Safari 5+, and IE 6+.
 * Correct `select` style inheritance in Firefox 4+ and Opera.
 */

button,
select {
    text-transform: none;
}

/**
 * 1. Avoid the WebKit bug in Android 4.0.* where (2) destroys native `audio`
 *    and `video` controls.
 * 2. Correct inability to style clickable `input` types in iOS.
 * 3. Improve usability and consistency of cursor style between image-type
 *    `input` and others.
 * 4. Remove inner spacing in IE 7 without affecting normal text inputs.
 *    Known issue: inner spacing remains in IE 6.
 */

button,
html input[type="button"], /* 1 */
input[type="reset"],
input[type="submit"] {
    -webkit-appearance: button; /* 2 */
    cursor: pointer; /* 3 */
    *overflow: visible;  /* 4 */
}

/**
 * Re-set default cursor for disabled elements.
 */

button[disabled],
html input[disabled] {
    cursor: default;
}

/**
 * 1. Address box sizing set to content-box in IE 8/9.
 * 2. Remove excess padding in IE 8/9.
 * 3. Remove excess padding in IE 7.
 *    Known issue: excess padding remains in IE 6.
 */

input[type="checkbox"],
input[type="radio"] {
    box-sizing: border-box; /* 1 */
    padding: 0; /* 2 */
    *height: 13px; /* 3 */
    *width: 13px; /* 3 */
}

/**
 * 1. Address `appearance` set to `searchfield` in Safari 5 and Chrome.
 * 2. Address `box-sizing` set to `border-box` in Safari 5 and Chrome
 *    (include `-moz` to future-proof).
 */

input[type="search"] {
    -webkit-appearance: textfield; /* 1 */
    -moz-box-sizing: content-box;
    -webkit-box-sizing: content-box; /* 2 */
    box-sizing: content-box;
}

/**
 * Remove inner padding and search cancel button in Safari 5 and Chrome
 * on OS X.
 */

input[type="search"]::-webkit-search-cancel-button,
input[type="search"]::-webkit-search-decoration {
    -webkit-appearance: none;
}

/**
 * Remove inner padding and border in Firefox 3+.
 */

button::-moz-focus-inner,
input::-moz-focus-inner {
    border: 0;
    padding: 0;
}

/**
 * 1. Remove default vertical scrollbar in IE 6/7/8/9.
 * 2. Improve readability and alignment in all browsers.
 */

textarea {
    overflow: auto; /* 1 */
    vertical-align: top; /* 2 */
}

/* ==========================================================================
   Tables
   ========================================================================== */

/**
 * Remove most spacing between table cells.
 */

table {
    border-collapse: collapse;
    border-spacing: 0;
}

  </style>

  <style type="text/css">
  
  html, body {
    margin: 0;
    padding: 0;
    min-height: 100%;
  }
  body {
    background: #fff;
    font-family: "Source Sans Pro", "Helvetica Neueue", Helvetica, sans;
    font-weight: 300;
    font-size: 16px;
    line-height: 1.6em;
  }
  #content {
    width: 70%;
    max-width: 850px;
    float: left;
    padding: 30px 60px;
    border-left: 1px solid #ddd;
  }
  #sidebar {
    width: 25%;
    float: left;
    padding: 30px;
    overflow: hidden;
  }
  #nav {
    font-size: 130%;
    margin: 0 0 15px 0;
  }

  #top {
    display: block;
    position: fixed;
    bottom: 5px;
    left: 5px;
    font-size: .85em;
    text-transform: uppercase;
  }

  #footer {
    font-size: .75em;
    padding: 5px 30px;
    border-top: 1px solid #ddd;
    text-align: right;
  }
    #footer p {
      margin: 0 0 0 30px;
      display: inline-block;
    }

  h1, h2, h3, h4, h5 {
    font-weight: 300;
  }
  h1 {
    font-size: 2.5em;
    line-height: 1.1em;
    margin: 0 0 .50em 0;
  }

  h2 {
    font-size: 1.75em;
    margin: 1em 0 .50em 0;
  }

  h3 {
    margin: 25px 0 10px 0;
  }

  h4 {
    margin: 0;
    font-size: 105%;
  }

  a {
    color: #058;
    text-decoration: none;
    transition: color .3s ease-in-out;
  }

  a:hover {
    color: #e08524;
    transition: color .3s ease-in-out;
  }

  pre, code, .mono, .name {
    font-family: "Ubuntu Mono", "Cousine", "DejaVu Sans Mono", monospace;
  }

  .title .name {
    font-weight: bold;
  }
  .section-title {
    margin-top: 2em;
  }
  .ident {
    color: #900;
  }

  code {
    background: #f9f9f9;
  } 

  pre {
    background: #fefefe;
    border: 1px solid #ddd;
    box-shadow: 2px 2px 0 #f3f3f3;
    margin: 0 30px;
    padding: 15px 30px;
  }

  .codehilite {
    margin: 0 30px 10px 30px;
  }

    .codehilite pre {
      margin: 0;
    }
    .codehilite .err { background: #ff3300; color: #fff !important; } 

  table#module-list {
    font-size: 110%;
  }

    table#module-list tr td:first-child {
      padding-right: 10px;
      white-space: nowrap;
    }

    table#module-list td {
      vertical-align: top;
      padding-bottom: 8px;
    }

      table#module-list td p {
        margin: 0 0 7px 0;
      }

  .def {
    display: table;
  }

    .def p {
      display: table-cell;
      vertical-align: top;
      text-align: left;
    }

    .def p:first-child {
      white-space: nowrap;
    }

    .def p:last-child {
      width: 100%;
    }


  #index {
    list-style-type: none;
    margin: 0;
    padding: 0;
  }
    ul#index .class_name {
      /* font-size: 110%; */
      font-weight: bold;
    }
    #index ul {
      margin: 0;
    }

  .item {
    margin: 0 0 15px 0;
  }

    .item .class {
      margin: 0 0 25px 30px;
    }

      .item .class ul.class_list {
        margin: 0 0 20px 0;
      }

    .item .name {
      background: #fafafa;
      margin: 0;
      font-weight: bold;
      padding: 5px 10px;
      border-radius: 3px;
      display: inline-block;
      min-width: 40%;
    }
      .item .name:hover {
        background: #f6f6f6;
      }

    .item .empty_desc {
      margin: 0 0 5px 0;
      padding: 0;
    }

    .item .inheritance {
      margin: 3px 0 0 30px;
    }

    .item .inherited {
      color: #666;
    }

    .item .desc {
      padding: 0 8px;
      margin: 0;
    }

      .item .desc p {
        margin: 0 0 10px 0;
      }

    .source_cont {
      margin: 0;
      padding: 0;
    }

    .source_link a {
      background: #ffc300;
      font-weight: 400;
      font-size: .75em;
      text-transform: uppercase;
      color: #fff;
      text-shadow: 1px 1px 0 #f4b700;
      
      padding: 3px 8px;
      border-radius: 2px;
      transition: background .3s ease-in-out;
    }
      .source_link a:hover {
        background: #FF7200;
        text-shadow: none;
        transition: background .3s ease-in-out;
      }

    .source {
      display: none;
      max-height: 600px;
      overflow-y: scroll;
      margin-bottom: 15px;
    }

      .source .codehilite {
        margin: 0;
      }

  .desc h1, .desc h2, .desc h3 {
    font-size: 100% !important;
  }
  .clear {
    clear: both;
  }

  @media all and (max-width: 950px) {
    #sidebar {
      width: 35%;
    }
    #content {
      width: 65%;
    }
  }
  @media all and (max-width: 650px) {
    #top {
      display: none;
    }
    #sidebar {
      float: none;
      width: auto;
    }
    #content {
      float: none;
      width: auto;
      padding: 30px;
    }

    #index ul {
      padding: 0;
      margin-bottom: 15px;
    }
    #index ul li {
      display: inline-block;
      margin-right: 30px;
    }
    #footer {
      text-align: left;
    }
    #footer p {
      display: block;
      margin: inherit;
    }
  }

  /*****************************/

  </style>

  <style type="text/css">
  .codehilite .hll { background-color: #ffffcc }
.codehilite  { background: #f8f8f8; }
.codehilite .c { color: #408080; font-style: italic } /* Comment */
.codehilite .err { border: 1px solid #FF0000 } /* Error */
.codehilite .k { color: #008000; font-weight: bold } /* Keyword */
.codehilite .o { color: #666666 } /* Operator */
.codehilite .ch { color: #408080; font-style: italic } /* Comment.Hashbang */
.codehilite .cm { color: #408080; font-style: italic } /* Comment.Multiline */
.codehilite .cp { color: #BC7A00 } /* Comment.Preproc */
.codehilite .cpf { color: #408080; font-style: italic } /* Comment.PreprocFile */
.codehilite .c1 { color: #408080; font-style: italic } /* Comment.Single */
.codehilite .cs { color: #408080; font-style: italic } /* Comment.Special */
.codehilite .gd { color: #A00000 } /* Generic.Deleted */
.codehilite .ge { font-style: italic } /* Generic.Emph */
.codehilite .gr { color: #FF0000 } /* Generic.Error */
.codehilite .gh { color: #000080; font-weight: bold } /* Generic.Heading */
.codehilite .gi { color: #00A000 } /* Generic.Inserted */
.codehilite .go { color: #888888 } /* Generic.Output */
.codehilite .gp { color: #000080; font-weight: bold } /* Generic.Prompt */
.codehilite .gs { font-weight: bold } /* Generic.Strong */
.codehilite .gu { color: #800080; font-weight: bold } /* Generic.Subheading */
.codehilite .gt { color: #0044DD } /* Generic.Traceback */
.codehilite .kc { color: #008000; font-weight: bold } /* Keyword.Constant */
.codehilite .kd { color: #008000; font-weight: bold } /* Keyword.Declaration */
.codehilite .kn { color: #008000; font-weight: bold } /* Keyword.Namespace */
.codehilite .kp { color: #008000 } /* Keyword.Pseudo */
.codehilite .kr { color: #008000; font-weight: bold } /* Keyword.Reserved */
.codehilite .kt { color: #B00040 } /* Keyword.Type */
.codehilite .m { color: #666666 } /* Literal.Number */
.codehilite .s { color: #BA2121 } /* Literal.String */
.codehilite .na { color: #7D9029 } /* Name.Attribute */
.codehilite .nb { color: #008000 } /* Name.Builtin */
.codehilite .nc { color: #0000FF; font-weight: bold } /* Name.Class */
.codehilite .no { color: #880000 } /* Name.Constant */
.codehilite .nd { color: #AA22FF } /* Name.Decorator */
.codehilite .ni { color: #999999; font-weight: bold } /* Name.Entity */
.codehilite .ne { color: #D2413A; font-weight: bold } /* Name.Exception */
.codehilite .nf { color: #0000FF } /* Name.Function */
.codehilite .nl { color: #A0A000 } /* Name.Label */
.codehilite .nn { color: #0000FF; font-weight: bold } /* Name.Namespace */
.codehilite .nt { color: #008000; font-weight: bold } /* Name.Tag */
.codehilite .nv { color: #19177C } /* Name.Variable */
.codehilite .ow { color: #AA22FF; font-weight: bold } /* Operator.Word */
.codehilite .w { color: #bbbbbb } /* Text.Whitespace */
.codehilite .mb { color: #666666 } /* Literal.Number.Bin */
.codehilite .mf { color: #666666 } /* Literal.Number.Float */
.codehilite .mh { color: #666666 } /* Literal.Number.Hex */
.codehilite .mi { color: #666666 } /* Literal.Number.Integer */
.codehilite .mo { color: #666666 } /* Literal.Number.Oct */
.codehilite .sa { color: #BA2121 } /* Literal.String.Affix */
.codehilite .sb { color: #BA2121 } /* Literal.String.Backtick */
.codehilite .sc { color: #BA2121 } /* Literal.String.Char */
.codehilite .dl { color: #BA2121 } /* Literal.String.Delimiter */
.codehilite .sd { color: #BA2121; font-style: italic } /* Literal.String.Doc */
.codehilite .s2 { color: #BA2121 } /* Literal.String.Double */
.codehilite .se { color: #BB6622; font-weight: bold } /* Literal.String.Escape */
.codehilite .sh { color: #BA2121 } /* Literal.String.Heredoc */
.codehilite .si { color: #BB6688; font-weight: bold } /* Literal.String.Interpol */
.codehilite .sx { color: #008000 } /* Literal.String.Other */
.codehilite .sr { color: #BB6688 } /* Literal.String.Regex */
.codehilite .s1 { color: #BA2121 } /* Literal.String.Single */
.codehilite .ss { color: #19177C } /* Literal.String.Symbol */
.codehilite .bp { color: #008000 } /* Name.Builtin.Pseudo */
.codehilite .fm { color: #0000FF } /* Name.Function.Magic */
.codehilite .vc { color: #19177C } /* Name.Variable.Class */
.codehilite .vg { color: #19177C } /* Name.Variable.Global */
.codehilite .vi { color: #19177C } /* Name.Variable.Instance */
.codehilite .vm { color: #19177C } /* Name.Variable.Magic */
.codehilite .il { color: #666666 } /* Literal.Number.Integer.Long */
  </style>

  <style type="text/css">
  
/* ==========================================================================
   EXAMPLE Media Queries for Responsive Design.
   These examples override the primary ('mobile first') styles.
   Modify as content requires.
   ========================================================================== */

@media only screen and (min-width: 35em) {
    /* Style adjustments for viewports that meet the condition */
}

@media print,
       (-o-min-device-pixel-ratio: 5/4),
       (-webkit-min-device-pixel-ratio: 1.25),
       (min-resolution: 120dpi) {
    /* Style adjustments for high resolution devices */
}

/* ==========================================================================
   Print styles.
   Inlined to avoid required HTTP connection: h5bp.com/r
   ========================================================================== */

@media print {
    * {
        background: transparent !important;
        color: #000 !important; /* Black prints faster: h5bp.com/s */
        box-shadow: none !important;
        text-shadow: none !important;
    }

    a,
    a:visited {
        text-decoration: underline;
    }

    a[href]:after {
        content: " (" attr(href) ")";
    }

    abbr[title]:after {
        content: " (" attr(title) ")";
    }

    /*
     * Don't show links for images, or javascript/internal links
     */

    .ir a:after,
    a[href^="javascript:"]:after,
    a[href^="#"]:after {
        content: "";
    }

    pre,
    blockquote {
        border: 1px solid #999;
        page-break-inside: avoid;
    }

    thead {
        display: table-header-group; /* h5bp.com/t */
    }

    tr,
    img {
        page-break-inside: avoid;
    }

    img {
        max-width: 100% !important;
    }

    @page {
        margin: 0.5cm;
    }

    p,
    h2,
    h3 {
        orphans: 3;
        widows: 3;
    }

    h2,
    h3 {
        page-break-after: avoid;
    }
}

  </style>

  <script type="text/javascript">
  function toggle(id, $link) {
    $node = document.getElementById(id);
    if (!$node)
    return;
    if (!$node.style.display || $node.style.display == 'none') {
    $node.style.display = 'block';
    $link.innerHTML = 'Hide source &nequiv;';
    } else {
    $node.style.display = 'none';
    $link.innerHTML = 'Show source &equiv;';
    }
  }
  </script>
</head>
<body>
<a href="#" id="top">Top</a>

<div id="container">
    
  
  <div id="sidebar">
    <h1>Index</h1>
    <ul id="index">
    <li class="set"><h3><a href="#header-variables">Module variables</a></h3>
      
  <ul>
    <li class="mono"><a href="#libagfs.stdout">stdout</a></li>
  </ul>

    </li>


    <li class="set"><h3><a href="#header-classes">Classes</a></h3>
      <ul>
        <li class="mono">
        <span class="class_name"><a href="#libagfs.agfs">agfs</a></span>
        
          
  <ul>
    <li class="mono"><a href="#libagfs.agfs.__init__">__init__</a></li>
    <li class="mono"><a href="#libagfs.agfs.MITMproxy">MITMproxy</a></li>
    <li class="mono"><a href="#libagfs.agfs.MITMproxyRQueues">MITMproxyRQueues</a></li>
    <li class="mono"><a href="#libagfs.agfs.changeintf">changeintf</a></li>
    <li class="mono"><a href="#libagfs.agfs.clonedev">clonedev</a></li>
    <li class="mono"><a href="#libagfs.agfs.createdb">createdb</a></li>
    <li class="mono"><a href="#libagfs.agfs.devWrite">devWrite</a></li>
    <li class="mono"><a href="#libagfs.agfs.deviceInfo">deviceInfo</a></li>
    <li class="mono"><a href="#libagfs.agfs.deviceInterfaces">deviceInterfaces</a></li>
    <li class="mono"><a href="#libagfs.agfs.findSelect">findSelect</a></li>
    <li class="mono"><a href="#libagfs.agfs.monInterfaceChng">monInterfaceChng</a></li>
    <li class="mono"><a href="#libagfs.agfs.releasedev">releasedev</a></li>
    <li class="mono"><a href="#libagfs.agfs.replaymsgs">replaymsgs</a></li>
    <li class="mono"><a href="#libagfs.agfs.searchmsgs">searchmsgs</a></li>
    <li class="mono"><a href="#libagfs.agfs.setupGadgetFS">setupGadgetFS</a></li>
    <li class="mono"><a href="#libagfs.agfs.sniffdevice">sniffdevice</a></li>
    <li class="mono"><a href="#libagfs.agfs.startMITMusbWifi">startMITMusbWifi</a></li>
    <li class="mono"><a href="#libagfs.agfs.startMonInterfaceChng">startMonInterfaceChng</a></li>
    <li class="mono"><a href="#libagfs.agfs.startSniffReadThread">startSniffReadThread</a></li>
    <li class="mono"><a href="#libagfs.agfs.stopMITMusbWifi">stopMITMusbWifi</a></li>
    <li class="mono"><a href="#libagfs.agfs.stopMonInterfaceChang">stopMonInterfaceChang</a></li>
    <li class="mono"><a href="#libagfs.agfs.stopSniffing">stopSniffing</a></li>
    <li class="mono"><a href="#libagfs.agfs.usblyzerparse">usblyzerparse</a></li>
  </ul>

        </li>
      </ul>
    </li>

    </ul>
  </div>

    <article id="content">
      
  

  


  <header id="section-intro">
  <h1 class="title"><span class="name">libagfs</span> module</h1>
  
  
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs', this);">Show source &equiv;</a></p>
  <div id="source-libagfs" class="source">
    <div class="codehilite"><pre><span></span><span class="ch">#!/usr/bin/python3</span>
<span class="n">__author__</span> <span class="o">=</span> <span class="s2">&quot;Ehab Hussein&quot;</span>
<span class="n">__credits__</span> <span class="o">=</span> <span class="p">[</span><span class="s1">&#39;Josep Pi Rodriguez&#39;</span><span class="p">,</span>    <span class="s1">&#39;Dani Martinez&#39;</span><span class="p">]</span>
<span class="n">__version__</span> <span class="o">=</span> <span class="s2">&quot;1.0&quot;</span>
<span class="n">__twitter__</span> <span class="o">=</span> <span class="s2">&quot;@0xRaindrop&quot;</span>
<span class="n">__status__</span> <span class="o">=</span> <span class="s2">&quot;Development&quot;</span>
<span class="c1">##################### Imports</span>
<span class="kn">import</span> <span class="nn">xmltodict</span>
<span class="kn">import</span> <span class="nn">platform</span>
<span class="kn">import</span> <span class="nn">binascii</span>
<span class="kn">from</span> <span class="nn">sys</span> <span class="kn">import</span> <span class="nb">exit</span><span class="p">,</span><span class="n">stdout</span>
<span class="kn">from</span> <span class="nn">os</span> <span class="kn">import</span> <span class="n">geteuid</span>
<span class="kn">from</span> <span class="nn">sqlalchemy</span> <span class="kn">import</span> <span class="n">MetaData</span><span class="p">,</span> <span class="n">create_engine</span><span class="p">,</span> <span class="n">String</span><span class="p">,</span> <span class="n">Integer</span><span class="p">,</span> <span class="n">Table</span><span class="p">,</span> <span class="n">Column</span><span class="p">,</span> <span class="n">inspect</span>
<span class="kn">import</span> <span class="nn">pprint</span>
<span class="kn">from</span> <span class="nn">time</span> <span class="kn">import</span> <span class="n">time</span><span class="p">,</span><span class="n">sleep</span>
<span class="kn">import</span> <span class="nn">json</span>
<span class="kn">import</span> <span class="nn">threading</span>


<span class="c1">###################### Pre-Checks</span>

<span class="k">if</span> <span class="nb">int</span><span class="p">(</span><span class="n">platform</span><span class="o">.</span><span class="n">python_version</span><span class="p">()[</span><span class="mi">0</span><span class="p">])</span> <span class="o">&lt;</span> <span class="mi">3</span><span class="p">:</span>
    <span class="k">print</span> <span class="p">(</span><span class="s2">&quot;Python 2.x or older are not supported. Make sure you are using python3</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
    <span class="nb">exit</span><span class="p">(</span><span class="o">-</span><span class="mi">1</span><span class="p">)</span>
<span class="k">if</span> <span class="n">geteuid</span><span class="p">()</span> <span class="o">!=</span> <span class="mi">0</span><span class="p">:</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Don&#39;t forget that this needs root privileges!&quot;</span><span class="p">)</span>
    <span class="nb">exit</span><span class="p">(</span><span class="o">-</span><span class="mi">1</span><span class="p">)</span>
<span class="k">if</span> <span class="nb">int</span><span class="p">(</span><span class="n">platform</span><span class="o">.</span><span class="n">uname</span><span class="p">()[</span><span class="mi">2</span><span class="p">][</span><span class="mi">0</span><span class="p">])</span> <span class="o">&lt;</span> <span class="mi">4</span><span class="p">:</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Seems like you have an incompatible kernel, upgrade to something &gt;= 4.x</span><span class="se">\n</span><span class="s2">This might not work properly..You have been warned!!!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;GadgetFS might not work!!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
<span class="k">try</span><span class="p">:</span>
    <span class="kn">import</span> <span class="nn">usb.core</span>
    <span class="kn">import</span> <span class="nn">usb.util</span>
<span class="k">except</span><span class="p">:</span>
    <span class="k">print</span> <span class="p">(</span><span class="s2">&quot;Seems like you done have pyusb installed.</span><span class="se">\n</span><span class="s2">[-]install it via pip:</span><span class="se">\n\t</span><span class="s2">[-]pip3 install pyusb&quot;</span><span class="p">)</span>
    <span class="nb">exit</span><span class="p">(</span><span class="o">-</span><span class="mi">1</span><span class="p">)</span>
<span class="k">try</span><span class="p">:</span>
    <span class="kn">import</span> <span class="nn">pika</span>
<span class="k">except</span><span class="p">:</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Man in the middle for USB will not work. install pika&quot;</span><span class="p">)</span>

<span class="c1">############auto gadgetFS class</span>

<span class="k">class</span> <span class="nc">agfs</span><span class="p">():</span>
    <span class="k">def</span> <span class="fm">__init__</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;&quot;&quot;</span>
<span class="s2">*******************************************************************************</span>
<span class="s2">*AutoGadgetFS: Automated USB testing based on gadgetfs*************************</span>
<span class="s2">*******************************************************************************     </span>
<span class="s2">        &quot;&quot;&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">createdb</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">name</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;create the sqlite table and columns for usblyzer dumps</span>
<span class="sd">        :param name: this receives a name for the database name to be created</span>
<span class="sd">        &quot;&quot;&quot;</span>

        <span class="k">try</span><span class="p">:</span>
            <span class="n">meta</span> <span class="o">=</span> <span class="n">MetaData</span><span class="p">()</span>
            <span class="n">db</span> <span class="o">=</span> <span class="n">create_engine</span><span class="p">(</span><span class="s1">&#39;sqlite:///</span><span class="si">%s</span><span class="s1">.db&#39;</span> <span class="o">%</span><span class="p">(</span><span class="n">name</span><span class="o">.</span><span class="n">strip</span><span class="p">()))</span>
            <span class="n">db</span><span class="o">.</span><span class="n">echo</span> <span class="o">=</span> <span class="bp">False</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">usblyzerdb</span> <span class="o">=</span> <span class="n">Table</span><span class="p">(</span>
            <span class="n">name</span><span class="o">.</span><span class="n">strip</span><span class="p">(),</span>
            <span class="n">meta</span><span class="p">,</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;Type&#39;</span><span class="p">,</span><span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;seq&#39;</span><span class="p">,</span> <span class="n">Integer</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;io&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>


            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;cie&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;Duration&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;DevObjAddr&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;irpaddr&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;RawDataSize&#39;</span><span class="p">,</span> <span class="n">Integer</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;RawData&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;RawBinary&#39;</span><span class="p">,</span><span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;replyfrom&#39;</span><span class="p">,</span> <span class="n">Integer</span><span class="p">))</span>
            <span class="n">meta</span><span class="o">.</span><span class="n">create_all</span><span class="p">(</span><span class="n">db</span><span class="p">)</span>
            <span class="k">return</span> <span class="n">db</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">usblyzerdb</span>
        <span class="k">except</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[Error] cannot create db</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">releasedev</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;releases the device and re-attaches the kernel driver&quot;&quot;&quot;</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Releasing the Interface&quot;</span><span class="p">)</span>
        <span class="n">usb</span><span class="o">.</span><span class="n">util</span><span class="o">.</span><span class="n">release_interface</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Attaching the kernel driver&quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">attach_kernel_driver</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Device released!&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">deviceInfo</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;gets the complete info only for any usb connected to the host&quot;&quot;&quot;</span>
        <span class="n">getusbs</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">find_all</span><span class="o">=</span><span class="bp">True</span><span class="p">)</span>
        <span class="n">devices</span> <span class="o">=</span> <span class="nb">dict</span><span class="p">(</span><span class="nb">enumerate</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;:&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;:&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span> <span class="k">for</span> <span class="n">dev</span> <span class="ow">in</span> <span class="n">getusbs</span><span class="p">))</span>
        <span class="k">for</span> <span class="n">key</span><span class="p">,</span> <span class="n">value</span> <span class="ow">in</span> <span class="n">devices</span><span class="o">.</span><span class="n">items</span><span class="p">():</span>
            <span class="k">print</span><span class="p">(</span><span class="n">key</span><span class="p">,</span> <span class="s2">&quot;:&quot;</span><span class="p">,</span> <span class="n">value</span><span class="p">)</span>
        <span class="n">hook</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;---&gt; Select a device: &quot;</span><span class="p">)</span>
        <span class="n">idProd</span><span class="p">,</span> <span class="n">idVen</span> <span class="o">=</span> <span class="n">devices</span><span class="p">[</span><span class="nb">int</span><span class="p">(</span><span class="n">hook</span><span class="p">)]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39;:&#39;</span><span class="p">)[</span><span class="mi">1</span><span class="p">:]</span>
        <span class="n">device</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">idVendor</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="n">idVen</span><span class="p">),</span> <span class="n">idProduct</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="n">idProd</span><span class="p">))</span>
        <span class="k">print</span><span class="p">(</span><span class="n">device</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">deviceInterfaces</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;get all interfaces and endpoints on the device</span>
<span class="sd">        Thanks to the pyusb tutorial&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="k">for</span> <span class="n">cfg</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Configuration Value: &quot;</span><span class="o">+</span><span class="nb">str</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">cfg</span><span class="o">.</span><span class="n">bConfigurationValue</span><span class="p">))</span> <span class="o">+</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
            <span class="k">for</span> <span class="n">intf</span> <span class="ow">in</span> <span class="n">cfg</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span> <span class="o">+=</span> <span class="mi">1</span>
                <span class="k">print</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\t</span><span class="s1">Interface number: &#39;</span> <span class="o">+</span> \
                                 <span class="nb">str</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">intf</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">))</span> <span class="o">+</span> \
                                 <span class="s1">&#39;,Alternate Setting: &#39;</span> <span class="o">+</span> \
                                 <span class="nb">str</span><span class="p">(</span><span class="n">intf</span><span class="o">.</span><span class="n">bAlternateSetting</span><span class="p">)</span> <span class="o">+</span> \
                                 <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
                <span class="k">for</span> <span class="n">ep</span> <span class="ow">in</span> <span class="n">intf</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\t\t</span><span class="s1">Endpoint Address: &#39;</span> <span class="o">+</span> \
                                     <span class="nb">hex</span><span class="p">(</span><span class="n">ep</span><span class="o">.</span><span class="n">bEndpointAddress</span><span class="p">)</span> <span class="o">+</span> \
                                     <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">changeintf</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;will allow you to change the interfaces you use with the device &quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">deviceInterfaces</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">precfg</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Configuration would you like to use: &quot;</span><span class="p">))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Interface would you like to use: &quot;</span><span class="p">))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Alternate setting would you like to use: &quot;</span><span class="p">))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">epin</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint IN would you like to use:[0x??] &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">epout</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint OUT would you like to use:[0x??] &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">is_kernel_driver_active</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">):</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">detach_kernel_driver</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">)</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Kernel driver detached from interface&quot;</span><span class="p">)</span>
            <span class="k">else</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Kernel driver not detached from interface!!!!&quot;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">set_configuration</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">precfg</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">get_active_configuration</span><span class="p">()</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="p">[(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span><span class="p">)]</span>
            <span class="n">usb</span><span class="o">.</span><span class="n">util</span><span class="o">.</span><span class="n">claim_interface</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">)</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Something went wrong while changing the interface</span><span class="se">\n</span><span class="s2">Error: &quot;</span><span class="p">,</span> <span class="n">e</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">findSelect</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;find your device and select it&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">getusbs</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">find_all</span><span class="o">=</span><span class="bp">True</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">devices</span> <span class="o">=</span> <span class="nb">dict</span><span class="p">(</span><span class="nb">enumerate</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;:&quot;</span><span class="o">+</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;:&quot;</span><span class="o">+</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span> <span class="k">for</span> <span class="n">dev</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">getusbs</span><span class="p">))</span>
        <span class="k">for</span> <span class="n">key</span><span class="p">,</span><span class="n">value</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">devices</span><span class="o">.</span><span class="n">items</span><span class="p">():</span>
            <span class="k">print</span><span class="p">(</span><span class="n">key</span><span class="p">,</span><span class="s2">&quot;:&quot;</span><span class="p">,</span><span class="n">value</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">hook</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;---&gt; Select a device: &quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">idProd</span><span class="p">,</span><span class="bp">self</span><span class="o">.</span><span class="n">idVen</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">devices</span><span class="p">[</span><span class="nb">int</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">hook</span><span class="p">)]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39;:&#39;</span><span class="p">)[</span><span class="mi">1</span><span class="p">:]</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">device</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">idVendor</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">idVen</span><span class="p">),</span><span class="n">idProduct</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">idProd</span><span class="p">))</span>
        <span class="k">print</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">))</span>
        <span class="n">detachKernel</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;do you want to detach the device from it&#39;s kernel driver: [y/n] &quot;</span><span class="p">))</span>
        <span class="k">if</span> <span class="n">detachKernel</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="sd">&quot;&quot;&quot;https://stackoverflow.com/questions/23203563/pyusb-device-claimed-detach-kernel-driver-return-entity-not-found&quot;&quot;&quot;</span>
                <span class="n">confer</span> <span class="o">=</span> <span class="mi">1</span>
                <span class="k">for</span> <span class="n">configurations</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Disabling Interfaces on configuration: </span><span class="si">%d</span><span class="s2">&quot;</span> <span class="o">%</span><span class="n">confer</span><span class="p">)</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Disabling interfaces :</span><span class="se">\n\t</span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span><span class="n">configurations</span><span class="o">.</span><span class="n">bNumInterfaces</span><span class="p">)</span>
                    <span class="k">for</span> <span class="n">inter</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">configurations</span><span class="o">.</span><span class="n">bNumInterfaces</span><span class="o">+</span><span class="mi">1</span><span class="p">):</span>
                        <span class="k">try</span><span class="p">:</span>
                            <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">is_kernel_driver_active</span><span class="p">(</span><span class="n">inter</span><span class="p">):</span>
                                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">detach_kernel_driver</span><span class="p">(</span><span class="n">inter</span><span class="p">)</span>
                                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Disabled interface: </span><span class="si">%d</span><span class="s2">&quot;</span> <span class="o">%</span><span class="n">inter</span><span class="p">)</span>
                        <span class="k">except</span><span class="p">:</span>
                            <span class="k">pass</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Kernel driver detached&quot;</span><span class="p">)</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">set_configuration</span><span class="p">()</span>
            <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Failed to detach the kernel driver from the interfaces.&quot;</span><span class="p">,</span><span class="n">e</span> <span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">deviceInterfaces</span><span class="p">()</span>
            <span class="k">if</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Do you want to reset the device? [y/n]: &quot;</span><span class="p">)</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">reset</span><span class="p">()</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">precfg</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Configuration would you like to use: &quot;</span><span class="p">))</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">get_active_configuration</span><span class="p">()</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Interface would you like to use: &quot;</span><span class="p">))</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Alternate setting would you like to use: &quot;</span><span class="p">))</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">epin</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint IN would you like to use: &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">epout</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint OUT would you like to use: &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="p">[(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span><span class="p">)]</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">killthread</span> <span class="o">=</span> <span class="mi">0</span>
            <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Couldn&#39;t get device configuration!&quot;</span><span class="p">)</span>

            <span class="n">claim</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Do you want pyUSB to claim the device interface: [y/n] &quot;</span><span class="p">))</span>
            <span class="k">if</span> <span class="n">claim</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
                    <span class="n">usb</span><span class="o">.</span><span class="n">util</span><span class="o">.</span><span class="n">claim_interface</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">)</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Checking HID report retrieval</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
                    <span class="k">print</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span><span class="p">)</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span> <span class="o">=</span> <span class="p">[]</span>
                        <span class="sd">&quot;&quot;&quot;Thanks https://wuffs.org/blog/mouse-adventures-part-5&quot;&quot;&quot;</span>
                        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span><span class="o">+</span><span class="mi">1</span><span class="p">):</span>
                            <span class="k">try</span><span class="p">:</span>
                                <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">binascii</span><span class="o">.</span><span class="n">hexlify</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">ctrl_transfer</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epin</span><span class="p">,</span><span class="mi">6</span><span class="p">,</span><span class="mh">0x2200</span><span class="p">,</span><span class="n">i</span><span class="p">,</span><span class="mh">0x400</span><span class="p">)))</span>
                                <span class="k">print</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">)</span>
                            <span class="k">except</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">USBError</span><span class="p">:</span>
                                <span class="k">pass</span>
                        <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">:</span>
                            <span class="k">print</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">)</span>
                        <span class="k">else</span><span class="p">:</span>
                            <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span> <span class="o">=</span> <span class="p">[]</span>
                    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                        <span class="k">print</span> <span class="p">(</span><span class="n">e</span><span class="p">)</span>
                        <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span> <span class="o">=</span> <span class="p">[]</span>
                        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Couldn&#39;t get a hid report but we have claimed the device.&quot;</span><span class="p">)</span>
        <span class="k">if</span> <span class="nb">type</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span> <span class="ow">is</span> <span class="nb">type</span><span class="p">(</span><span class="bp">None</span><span class="p">):</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span> <span class="o">=</span> <span class="s2">&quot;UnkManufacturer&quot;</span>
        <span class="k">else</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">manufacturer</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span> <span class="o">+</span> <span class="s2">&quot;-&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;-&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;-&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">time</span><span class="p">())</span>
        <span class="n">cloneit</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Do you want to save this device&#39;s information?[y/n]&quot;</span><span class="p">)</span>
        <span class="k">if</span> <span class="n">cloneit</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">clonedev</span><span class="p">()</span>

    <span class="k">def</span> <span class="nf">monInterfaceChng</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">ven</span><span class="p">,</span><span class="n">prod</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;thread in charge of monitoring interfaces for changes</span>
<span class="sd">        :param ven: receives the vendorID of the device</span>
<span class="sd">        :param prod: receives the productID of the device</span>
<span class="sd">        :return: None</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="n">temp</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">)</span>
        <span class="k">while</span> <span class="bp">True</span><span class="p">:</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">monIntKill</span> <span class="o">==</span> <span class="mi">1</span><span class="p">:</span>
                        <span class="k">break</span>
                    <span class="n">device</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">idVendor</span><span class="o">=</span><span class="n">ven</span><span class="p">,</span> <span class="n">idProduct</span><span class="o">=</span><span class="n">prod</span><span class="p">)</span>
                    <span class="k">if</span> <span class="n">temp</span> <span class="o">!=</span> <span class="nb">str</span><span class="p">(</span><span class="n">device</span><span class="p">):</span>
                        <span class="n">temp</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="n">device</span><span class="p">)</span>
                        <span class="n">stdout</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;</span><span class="se">\n</span><span class="s2">Device Interfaces have changed!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
                        <span class="n">stdout</span><span class="o">.</span><span class="n">flush</span><span class="p">()</span>
                    <span class="n">sleep</span><span class="p">(</span><span class="mi">10</span><span class="p">)</span>
                <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">startMonInterfaceChng</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;This method Allows you to monitor a device ever 10 second incase it suddenly changes its configuration.</span>
<span class="sd">        Like when switching and Android phone from MTP to PTP . you&#39;ll get a notification so you can check</span>
<span class="sd">        your inferfaces and adapt to that change using changeintf() method</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Interface monitoring thread has started.&quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntKill</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntThread</span> <span class="o">=</span> <span class="n">threading</span><span class="o">.</span><span class="n">Thread</span><span class="p">(</span><span class="n">target</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">monInterfaceChng</span><span class="p">,</span><span class="n">args</span><span class="o">=</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">,</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">,))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntThread</span><span class="o">.</span><span class="n">start</span><span class="p">()</span>

    <span class="k">def</span> <span class="nf">stopMonInterfaceChang</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;Stops the interface monitor thread&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntKill</span> <span class="o">=</span> <span class="mi">1</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntThread</span><span class="o">.</span><span class="n">join</span><span class="p">()</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Monitoring of interface changes has stopped&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">stopSniffing</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;Kills the sniffing thread&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">killthread</span> <span class="o">=</span> <span class="mi">1</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">readerThread</span><span class="o">.</span><span class="n">join</span><span class="p">()</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Sniffing has stopped successfully!&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">startSniffReadThread</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">endpoint</span><span class="o">=</span><span class="bp">None</span><span class="p">,</span> <span class="n">pts</span><span class="o">=</span><span class="bp">None</span><span class="p">,</span> <span class="n">queue</span><span class="o">=</span><span class="bp">None</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot; This is a thread to continuously read the replies from the device and dependent on what you pass to the method either pts or queue</span>
<span class="sd">       :param endpoint: endpoint address you want to read from</span>
<span class="sd">       :param pts: if you want to read the device without queues and send output to a specific tty</span>
<span class="sd">       :param queue: is you will use the queues for a full proxy between target and host</span>
<span class="sd">       :return: None</span>
<span class="sd">       &quot;&quot;&quot;</span>

        <span class="k">if</span> <span class="n">pts</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span><span class="p">:</span>
            <span class="n">mypts</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Open a new terminal and type &#39;tty&#39; and input the pts number: (/dev/pts/X) &quot;</span><span class="p">)</span>
            <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Press Enter when ready..on </span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="n">mypts</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">readerThread</span> <span class="o">=</span> <span class="n">threading</span><span class="o">.</span><span class="n">Thread</span><span class="p">(</span><span class="n">target</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">sniffdevice</span><span class="p">,</span> <span class="n">args</span><span class="o">=</span><span class="p">(</span><span class="n">endpoint</span><span class="p">,</span> <span class="n">pts</span><span class="p">,</span> <span class="n">queue</span><span class="p">,))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">readerThread</span><span class="o">.</span><span class="n">start</span><span class="p">()</span>

    <span class="k">def</span> <span class="nf">sniffdevice</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">endpoint</span><span class="p">,</span> <span class="n">pts</span><span class="p">,</span> <span class="n">queue</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot; read the communication between the device to hosts</span>
<span class="sd">       :param endpoint: endpoint address you want to read from</span>
<span class="sd">       :param pts: if you want to read the device without queues and send output to a specific tty</span>
<span class="sd">       :param queue: is you will use the queues for a full proxy between target and host</span>
<span class="sd">       :return: None</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">with</span> <span class="nb">open</span><span class="p">(</span><span class="s1">&#39;</span><span class="si">%s</span><span class="s1">&#39;</span><span class="o">%</span><span class="p">(</span><span class="n">pts</span><span class="o">.</span><span class="n">strip</span><span class="p">()),</span> <span class="s1">&#39;w&#39;</span><span class="p">)</span> <span class="k">as</span> <span class="n">ptsx</span><span class="p">:</span>
            <span class="k">while</span> <span class="bp">True</span><span class="p">:</span>
                <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">killthread</span> <span class="o">==</span> <span class="mi">1</span><span class="p">:</span>
                    <span class="n">ptsx</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;Thread Terminated Successfully&quot;</span><span class="p">)</span>
                    <span class="k">break</span>
                <span class="k">try</span><span class="p">:</span>
                        <span class="n">ptsx</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="n">binascii</span><span class="o">.</span><span class="n">hexlify</span><span class="p">(</span><span class="nb">bytearray</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">read</span><span class="p">(</span><span class="n">endpoint</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">)))</span><span class="o">.</span><span class="n">decode</span><span class="p">(</span><span class="s1">&#39;utf-8&#39;</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;</span><span class="se">\r\n</span><span class="s2">&quot;</span><span class="p">)</span>
                        <span class="n">ptsx</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;-----------------^^^FROM DEVICE^^^----------------</span><span class="se">\r\n</span><span class="s2">&quot;</span><span class="p">)</span>
                        <span class="n">sleep</span><span class="p">(</span><span class="mf">0.5</span><span class="p">)</span>
                <span class="k">except</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">USBError</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                    <span class="k">if</span> <span class="n">e</span><span class="o">.</span><span class="n">args</span> <span class="o">==</span> <span class="p">(</span><span class="s1">&#39;Operation timed out</span><span class="se">\r\n</span><span class="s1">&#39;</span><span class="p">,):</span>
                        <span class="k">pass</span>
                    <span class="k">pass</span>

    <span class="k">def</span> <span class="nf">startMITMusbWifi</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">isQconnected</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">startMITMProxyThread</span> <span class="o">=</span> <span class="n">threading</span><span class="o">.</span><span class="n">Thread</span><span class="p">(</span><span class="n">target</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">MITMproxy</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">startMITMProxyThread</span><span class="o">.</span><span class="n">start</span><span class="p">()</span>

    <span class="k">def</span> <span class="nf">stopMITMusbWifi</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">isQconnected</span> <span class="o">=</span> <span class="mi">1</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qconnect2</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qconnect</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">startMITMProxyThread</span><span class="o">.</span><span class="n">join</span><span class="p">()</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;MITM Proxy has now been terminated!&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">MITMproxyRQueues</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">ch</span><span class="p">,</span> <span class="n">method</span><span class="p">,</span> <span class="n">properties</span><span class="p">,</span> <span class="n">body</span><span class="p">):</span>

        <span class="k">print</span><span class="p">(</span><span class="n">body</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epout</span><span class="p">,</span><span class="n">binascii</span><span class="o">.</span><span class="n">unhexlify</span><span class="p">(</span><span class="n">body</span><span class="p">))</span>
        <span class="c1">#if response:</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qchannel2</span><span class="o">.</span><span class="n">basic_publish</span><span class="p">(</span><span class="n">exchange</span><span class="o">=</span><span class="s1">&#39;agfs&#39;</span><span class="p">,</span> <span class="n">routing_key</span><span class="o">=</span><span class="s1">&#39;tohst&#39;</span><span class="p">,</span>
                                     <span class="n">body</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">read</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epin</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">))</span>
        <span class="n">ch</span><span class="o">.</span><span class="n">basic_ack</span><span class="p">(</span><span class="n">delivery_tag</span><span class="o">=</span><span class="n">method</span><span class="o">.</span><span class="n">delivery_tag</span><span class="p">)</span>


    <span class="k">def</span> <span class="nf">MITMproxy</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qcreds</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">PlainCredentials</span><span class="p">(</span><span class="s1">&#39;autogfs&#39;</span><span class="p">,</span> <span class="s1">&#39;usb4ever&#39;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">ConnectionParameters</span><span class="p">(</span><span class="s1">&#39;localhost&#39;</span><span class="p">,</span> <span class="mi">5672</span><span class="p">,</span> <span class="s1">&#39;/&#39;</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">qcreds</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qconnect</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">BlockingConnection</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">qconnect</span><span class="o">.</span><span class="n">channel</span><span class="p">()</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span><span class="o">.</span><span class="n">basic_qos</span><span class="p">(</span><span class="n">prefetch_count</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span><span class="o">.</span><span class="n">basic_consume</span><span class="p">(</span><span class="n">on_message_callback</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">MITMproxyRQueues</span><span class="p">,</span> <span class="n">queue</span><span class="o">=</span><span class="s1">&#39;todevice&#39;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qcreds2</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">PlainCredentials</span><span class="p">(</span><span class="s1">&#39;autogfs&#39;</span><span class="p">,</span> <span class="s1">&#39;usb4ever&#39;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams2</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">ConnectionParameters</span><span class="p">(</span><span class="s1">&#39;localhost&#39;</span><span class="p">,</span> <span class="mi">5672</span><span class="p">,</span> <span class="s1">&#39;/&#39;</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">qcreds2</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qconnect2</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">BlockingConnection</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams2</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel2</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">qconnect2</span><span class="o">.</span><span class="n">channel</span><span class="p">()</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Connected to RabbitMQ, starting consumption!&quot;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Connected to exchange, we can send to host!&quot;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span><span class="o">.</span><span class="n">start_consuming</span><span class="p">()</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;MITM Proxy stopped!&quot;</span><span class="p">)</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">devWrite</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">endpoint</span><span class="p">,</span><span class="n">payload</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;To use this with a method you would write make sure to run the startSniffReadThread() method first so you can monitor</span>
<span class="sd">        responses&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="n">endpoint</span><span class="p">,</span><span class="n">payload</span><span class="p">)</span>

<span class="c1">#need cleanup i dont like how the mesages are sent</span>
    <span class="k">def</span> <span class="nf">replaymsgs</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">direction</span><span class="o">=</span><span class="bp">None</span><span class="p">,</span> <span class="n">sequence</span><span class="o">=</span><span class="bp">None</span> <span class="p">,</span> <span class="n">message</span><span class="o">=</span><span class="bp">None</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;This method searches the USBLyzer parsed database and give you the option replay a message or all messages from host to device</span>
<span class="sd">        :param direction: in or out</span>
<span class="sd">        :param sequence: the sequence number you would like to select to reply</span>
<span class="sd">        :param message: will allow you to send your selected message</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="n">count</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">:</span>
                <span class="k">if</span> <span class="n">sequence</span> <span class="ow">is</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">direction</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">message</span> <span class="ow">is</span> <span class="bp">None</span><span class="p">:</span>
                    <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="s1">&#39;select RawBinary from &quot;</span><span class="si">%s</span><span class="s1">&quot; where io=&quot;</span><span class="si">%s</span><span class="s1">&quot;&#39;</span><span class="o">%</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">,</span><span class="n">direction</span><span class="p">))</span><span class="o">.</span><span class="n">fetchall</span><span class="p">()</span>
                    <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span><span class="p">:</span>
                                <span class="n">count</span> <span class="o">+=</span> <span class="mi">1</span>
                                <span class="k">try</span><span class="p">:</span>
                                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">] ++++++++++v TO DEVICE v+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                                    <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epout</span><span class="p">,</span> <span class="n">i</span><span class="p">[</span><span class="mi">0</span><span class="p">],</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">)</span>
                                    <span class="k">print</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="mi">0</span><span class="p">])</span>
                                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">]++++++++++^ TO DEVICE ^+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                                    <span class="n">sleep</span><span class="p">(</span><span class="mf">0.5</span><span class="p">)</span>
                                <span class="k">except</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">USBError</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">] ++++++++++v TO DEVICE v+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                                    <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>
                                    <span class="k">if</span> <span class="n">e</span><span class="o">.</span><span class="n">args</span> <span class="o">==</span> <span class="p">(</span><span class="s1">&#39;Operation timed out&#39;</span><span class="p">,):</span>
                                        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;timedout</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
                                        <span class="k">continue</span>
                                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">]++++++++++^ TO DEVICE ^+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                <span class="k">elif</span> <span class="n">sequence</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">direction</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">message</span> <span class="ow">is</span> <span class="bp">None</span><span class="p">:</span>
                    <span class="n">count</span> <span class="o">+=</span> <span class="mi">1</span>
                    <span class="c1">#Not implemented yet</span>
                    <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="s1">&#39;select RawBinary from &quot;</span><span class="si">%s</span><span class="s1">&quot; where io=&quot;</span><span class="si">%s</span><span class="s1">&quot; and seq=</span><span class="si">%d</span><span class="s1">&#39;</span> <span class="o">%</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">,</span> <span class="n">direction</span><span class="p">,</span><span class="n">sequence</span><span class="p">))</span><span class="o">.</span><span class="n">fetchall</span><span class="p">()</span>
                    <span class="n">pprint</span><span class="o">.</span><span class="n">pprint</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span><span class="p">[</span><span class="mi">0</span><span class="p">][</span><span class="mi">0</span><span class="p">])</span>
                <span class="k">elif</span> <span class="n">message</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Sending your custom message.&quot;</span><span class="p">)</span>
                    <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epout</span><span class="p">,</span> <span class="n">message</span><span class="p">)</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Can&#39;t find messages with your search</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>


    <span class="k">def</span> <span class="nf">searchmsgs</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;</span>
<span class="sd">        This method allows you to search and select all messages for a pattern</span>

<span class="sd">        this method does not return anything</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="n">_cols</span> <span class="o">=</span> <span class="n">inspect</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbObj</span><span class="p">)</span>
        <span class="n">_coldict</span> <span class="o">=</span> <span class="p">{}</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">_names</span><span class="o">=</span> <span class="n">_cols</span><span class="o">.</span><span class="n">get_columns</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;id-&gt;Column&quot;</span><span class="p">)</span>
        <span class="k">for</span> <span class="n">i</span><span class="p">,</span><span class="n">j</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">_names</span><span class="p">):</span>
            <span class="n">_coldict</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">j</span><span class="p">[</span><span class="s1">&#39;name&#39;</span><span class="p">]</span>
        <span class="n">pprint</span><span class="o">.</span><span class="n">pprint</span><span class="p">(</span><span class="n">_coldict</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">colSelection</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Search in which column id: &quot;</span><span class="p">))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">searcher</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Enter search text: &quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="s1">&#39;select * from &quot;</span><span class="si">%s</span><span class="s1">&quot; where </span><span class="si">%s</span><span class="s1"> like &quot;</span><span class="si">%%%s%%</span><span class="s1">&quot;&#39;</span>\
                                                     <span class="o">%</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">,</span> <span class="n">_coldict</span><span class="p">[</span><span class="bp">self</span><span class="o">.</span><span class="n">colSelection</span><span class="p">],</span> <span class="bp">self</span><span class="o">.</span><span class="n">searcher</span><span class="p">))</span><span class="o">.</span><span class="n">fetchall</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span> <span class="o">=</span> <span class="p">{}</span>
        <span class="k">for</span> <span class="n">i</span><span class="p">,</span><span class="n">j</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span><span class="p">):</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">j</span>
        <span class="n">pprint</span><span class="o">.</span><span class="n">pprint</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">msgSelected</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span><span class="p">[</span><span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Which message id to select: &quot;</span><span class="p">))]</span>
        <span class="k">print</span> <span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">msgSelected</span><span class="p">)</span>


    <span class="k">def</span> <span class="nf">usblyzerparse</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">dbname</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;This method will parse your xml exported from usblyzer and then import them into a database</span>

<span class="sd">        :param dbname: this parameter is used to create a sqlite database in the folder ./databases with the specified name passed.</span>

<span class="sd">        this method returns nothing</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">dbname</span> <span class="o">=</span> <span class="s2">&quot;databases/&quot;</span><span class="o">+</span><span class="n">dbname</span><span class="o">+</span><span class="s2">&quot;_&quot;</span><span class="o">+</span><span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Creating Tables&quot;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">dbObj</span><span class="p">,</span><span class="n">_table</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">createdb</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">connection</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">dbObj</span><span class="o">.</span><span class="n">connect</span><span class="p">()</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">transaction</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">begin</span><span class="p">()</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">xmlfile</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Enter  Path to USBlyzer xml dump: &quot;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Parsing the file..&quot;</span><span class="p">)</span>
            <span class="k">with</span> <span class="nb">open</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">xmlfile</span><span class="p">)</span> <span class="k">as</span> <span class="n">fd</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">xmlobj</span> <span class="o">=</span> <span class="n">xmltodict</span><span class="o">.</span><span class="n">parse</span><span class="p">(</span><span class="n">fd</span><span class="o">.</span><span class="n">read</span><span class="p">())</span>
            <span class="k">print</span> <span class="p">(</span><span class="s2">&quot;Inserting into database..&quot;</span><span class="p">)</span>
            <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">xmlobj</span><span class="p">[</span><span class="s1">&#39;USBlyzerXmlReport&#39;</span><span class="p">][</span><span class="s1">&#39;Items&#39;</span><span class="p">][</span><span class="s1">&#39;Item&#39;</span><span class="p">]:</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_type</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;Type&#39;</span><span class="p">]</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_type</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_duration</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;Duration&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39; &#39;</span><span class="p">)[</span><span class="mi">0</span><span class="p">]</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_duration</span> <span class="o">=</span> <span class="s1">&#39;0.0&#39;</span>
                    <span class="k">if</span> <span class="s2">&quot;-&quot;</span> <span class="ow">in</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;Seq&#39;</span><span class="p">]:</span>
                        <span class="n">_seq</span><span class="p">,</span> <span class="n">_replyfrom</span>  <span class="o">=</span> <span class="nb">map</span><span class="p">(</span><span class="nb">int</span><span class="p">,</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;Seq&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s2">&quot;-&quot;</span><span class="p">))</span>
                    <span class="k">else</span><span class="p">:</span>
                        <span class="n">_seq</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;Seq&#39;</span><span class="p">])</span> <span class="c1">#seq</span>
                        <span class="n">_replyfrom</span> <span class="o">=</span> <span class="mi">0</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_io</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;IO&#39;</span><span class="p">]</span> <span class="c1">#IO</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_io</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_cie</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;CIE&#39;</span><span class="p">]</span> <span class="c1">#CIE</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_cie</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_devObj</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;DevObjAddr&#39;</span><span class="p">]</span> <span class="c1">#devobjaddr</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_devObj</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_irpAddr</span><span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;IrpAddr&#39;</span><span class="p">]</span>  <span class="c1"># irpaddr</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_irpAddr</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_mSize</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;RawDataSize&#39;</span><span class="p">])</span> <span class="c1"># raw size</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_mSize</span> <span class="o">=</span> <span class="mi">0</span>
                    <span class="k">try</span><span class="p">:</span>
                       <span class="n">_mData</span> <span class="o">=</span> <span class="s1">&#39;&#39;</span><span class="o">.</span><span class="n">join</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;RawData&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">split</span><span class="p">())</span>
                       <span class="n">_mDataAscii</span> <span class="o">=</span> <span class="n">binascii</span><span class="o">.</span><span class="n">unhexlify</span><span class="p">(</span><span class="n">_mData</span><span class="p">)</span>
                    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                        <span class="n">_mData</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                        <span class="n">_mDataAscii</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                            <span class="n">_insert</span> <span class="o">=</span> <span class="n">_table</span><span class="o">.</span><span class="n">insert</span><span class="p">()</span><span class="o">.</span><span class="n">values</span><span class="p">(</span>
                                <span class="n">Type</span> <span class="o">=</span> <span class="n">_type</span><span class="p">,</span>
                                <span class="n">seq</span><span class="o">=</span><span class="n">_seq</span><span class="p">,</span>
                                <span class="n">io</span><span class="o">=</span><span class="n">_io</span><span class="p">,</span>
                                <span class="n">cie</span><span class="o">=</span><span class="n">_cie</span><span class="p">,</span>
                                <span class="n">Duration</span><span class="o">=</span><span class="n">_duration</span><span class="p">,</span>
                                <span class="n">DevObjAddr</span> <span class="o">=</span><span class="n">_devObj</span><span class="p">,</span>
                                <span class="n">irpaddr</span><span class="o">=</span><span class="n">_irpAddr</span><span class="p">,</span>
                                <span class="n">RawDataSize</span> <span class="o">=</span> <span class="n">_mSize</span><span class="p">,</span>
                                <span class="n">RawData</span> <span class="o">=</span><span class="n">_mData</span><span class="p">,</span>
                                <span class="n">RawBinary</span> <span class="o">=</span> <span class="n">_mDataAscii</span><span class="p">,</span>
                                <span class="n">replyfrom</span> <span class="o">=</span><span class="n">_replyfrom</span><span class="p">)</span>
                            <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="n">_insert</span><span class="p">)</span>
                    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;unable to insert data into database!&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>
                        <span class="k">break</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">transaction</span><span class="o">.</span><span class="n">commit</span><span class="p">()</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Unable to create or parse!&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>


    <span class="k">def</span> <span class="nf">clonedev</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;</span>
<span class="sd">        This method does not need any parameters it only saves a backup of the device incase you need to share it or use it later.</span>
<span class="sd">        saves the device information in the ./clones/ directory.</span>

<span class="sd">        The best option is to allow Agfs to claim the interfaces prior to cloning it as we need to gather more info on the device</span>
<span class="sd">        before we clone it.</span>

<span class="sd">        This method returns nothing.</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span>
            <span class="k">except</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Claim the interfaces before trying to clone the device. We need some info&quot;</span><span class="p">)</span>
                <span class="k">return</span> <span class="s2">&quot;Cloning Failed&quot;</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bmAttributes</span>
            <span class="k">except</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Claim the interfaces before trying to clone the device. We need some info&quot;</span><span class="p">)</span>
                <span class="k">return</span> <span class="s2">&quot;Cloning Failed&quot;</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bMaxPower</span>
            <span class="k">except</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Claim the interfaces before trying to clone the device. We need some info&quot;</span><span class="p">)</span>
                <span class="k">return</span> <span class="s2">&quot;Cloning Failed&quot;</span>
            <span class="n">cloner</span> <span class="o">=</span> <span class="nb">open</span><span class="p">(</span><span class="s2">&quot;clones/</span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span><span class="p">,</span> <span class="s1">&#39;w&#39;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;setting up: </span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Creating backup of device</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">devJson</span> <span class="o">=</span> <span class="n">json</span><span class="o">.</span><span class="n">dumps</span><span class="p">({</span><span class="s2">&quot;idVen&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">),</span>\
                                  <span class="s2">&quot;idProd&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">),</span>\
                                  <span class="s2">&quot;manufacturer&quot;</span><span class="p">:</span><span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">,</span>\
                                  <span class="s2">&quot;bcdDev&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdDevice</span><span class="p">),</span>\
                                  <span class="s2">&quot;bcdUSB&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdUSB</span><span class="p">),</span>\
                                  <span class="s2">&quot;serial&quot;</span><span class="p">:</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">serial_number</span><span class="p">,</span>\
                                  <span class="s2">&quot;bDevClass&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceClass</span><span class="p">),</span>\
                                  <span class="s2">&quot;bDevSubClass&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceSubClass</span><span class="p">),</span>\
                                  <span class="s2">&quot;protocol&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceProtocol</span><span class="p">),</span>\
                                  <span class="s2">&quot;MaxPacketSize&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">),</span>\
                                  <span class="s2">&quot;hidreport&quot;</span><span class="p">:</span><span class="s1">&#39;,&#39;</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">i</span><span class="o">.</span><span class="n">decode</span><span class="p">(</span><span class="s1">&#39;utf-8&#39;</span><span class="p">)</span> <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">]),</span>\
                                  <span class="s2">&quot;bmAttributes&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bmAttributes</span><span class="p">),</span>\
                                  <span class="s2">&quot;MaxPower&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bMaxPower</span><span class="p">),</span>
                                  <span class="s2">&quot;product&quot;</span><span class="p">:</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">product</span><span class="p">})</span>
            <span class="n">cloner</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devJson</span><span class="p">)</span>
            <span class="n">cloner</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\n</span><span class="s1">++++++</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
            <span class="n">cloner</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;</span><span class="se">\n\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;- Done: Device settings copied to file.</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">cloner</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Cannot clone the device!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">setupGadgetFS</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot; setup variables for gadgetFS : Linux Only, on Raspberry Pi Zero best option</span>
<span class="sd">        This method does not require any parameters.</span>
<span class="sd">        calling this method creates a bash script file inside the directory ./gadgetscripts/ which can then be pushed</span>
<span class="sd">        and executed on the pi Zero to emulate the device being tested.</span>

<span class="sd">        This method returns nothing.</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="n">agfsscr</span> <span class="o">=</span> <span class="nb">open</span><span class="p">(</span><span class="s2">&quot;gadgetscripts/&quot;</span><span class="o">+</span><span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span><span class="o">+</span><span class="s2">&quot;.sh&quot;</span><span class="p">,</span><span class="s1">&#39;w&#39;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;setting up: &quot;</span><span class="o">+</span><span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Aquiring info about the device for Gadetfs</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">idVen</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span>
            <span class="n">idProd</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span>
            <span class="n">manufacturer</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span>
            <span class="n">bcdDev</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdDevice</span><span class="p">)</span>
            <span class="n">bcdUSB</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdUSB</span><span class="p">)</span>
            <span class="n">serial</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">serial_number</span>
            <span class="sd">&quot;&quot;&quot;http://irq5.io/2016/12/22/raspberry-pi-zero-as-multiple-usb-gadgets/&quot;&quot;&quot;</span>
            <span class="n">windows</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;are you going to configure this gadget to work with windows [y/n] ?&quot;</span><span class="p">)</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span>
            <span class="k">if</span> <span class="n">windows</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
                <span class="n">bDevClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="mh">0xEF</span><span class="p">)</span>
                <span class="n">bDevSubClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="mh">0x02</span><span class="p">)</span>
                <span class="n">protocol</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="mh">0x01</span><span class="p">)</span>
            <span class="k">else</span><span class="p">:</span>
                <span class="n">bDevClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceClass</span><span class="p">)</span>
                <span class="n">bDevSubClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceSubClass</span><span class="p">)</span>
                <span class="n">protocol</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceProtocol</span><span class="p">)</span>
            <span class="n">MaxPacketSize</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">)</span>
            <span class="k">if</span> <span class="nb">len</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">)</span> <span class="o">!=</span> <span class="mi">0</span><span class="p">:</span>
                <span class="k">for</span> <span class="n">i</span><span class="p">,</span><span class="n">j</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">):</span>
                    <span class="k">print</span><span class="p">(</span><span class="n">i</span><span class="p">,</span><span class="s2">&quot;] &quot;</span><span class="p">,</span><span class="n">j</span><span class="p">)</span>
                <span class="n">hidq</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Which report would you like to use? &quot;</span><span class="p">))</span>
                <span class="n">hidreport</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">[</span><span class="n">hidq</span><span class="p">]</span>
            <span class="k">else</span><span class="p">:</span>
                <span class="n">hidreport</span><span class="o">=</span><span class="s1">&#39;&#39;</span><span class="o">.</span><span class="n">encode</span><span class="p">(</span><span class="s1">&#39;utf-8&#39;</span><span class="p">)</span>
            <span class="n">bmAttributes</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bmAttributes</span><span class="p">)</span>
            <span class="n">MaxPower</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bMaxPower</span><span class="p">)</span>
            <span class="n">product</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">product</span>
            <span class="n">basedir</span> <span class="o">=</span> <span class="s2">&quot;/sys/kernel/config/usb_gadget&quot;</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;- Creating Bash script!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;#!/bin/bash</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;rmmod g_serial</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;modprobe libcomposite</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;cd /sys/kernel/config/usb_gadget/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir g &amp;&amp; cd g</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir -p /sys/kernel/config/usb_gadget/g/strings/0x409/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir -p /sys/kernel/config/usb_gadget/g/functions/hid.usb0/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir -p /sys/kernel/config/usb_gadget/g/configs/c.1/strings/0x409/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/idVendor</span><span class="se">\n</span><span class="s2">&quot;</span><span class="o">%</span><span class="p">(</span><span class="n">idVen</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/idProduct</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">idProd</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bcdDevice</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bcdDev</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bcdUSB</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bcdUSB</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bDeviceClass</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bDevClass</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bDeviceSubClass</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bDevSubClass</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bDeviceProtocol</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">protocol</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bMaxPacketSize0</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">MaxPacketSize</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/strings/0x409/serialnumber</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">serial</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/strings/0x409/manufacturer</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">manufacturer</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/strings/0x409/product</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">product</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/configs/c.1/MaxPower</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">MaxPower</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/configs/c.1/bmAttributes</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bmAttributes</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;Default Configuration&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/configs/c.1/strings/0x409/configuration</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span><span class="p">(</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/protocol</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span><span class="p">(</span><span class="n">protocol</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/report_length</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">hidreport</span><span class="p">),</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/subclass</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bDevSubClass</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; | xxd -r -ps &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/report_desc</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">hidreport</span><span class="o">.</span><span class="n">decode</span><span class="p">(</span><span class="s2">&quot;utf-8&quot;</span><span class="p">)</span> <span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;ln -s </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0 </span><span class="si">%s</span><span class="s2">/g/configs/c.1</span><span class="se">\n</span><span class="s2">&quot;</span><span class="o">%</span><span class="p">(</span><span class="n">basedir</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;udevadm settle -t 5 || :</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;ls /sys/class/udc/ &gt; </span><span class="si">%s</span><span class="s2">/g/UDC</span><span class="se">\n</span><span class="s2">&quot;</span><span class="o">%</span><span class="p">(</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;- Done wrote bash script. Try testing your gadget</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;You need to call FindSelect() then clonedev() method method prior to setting up GadgetFS&quot;</span><span class="p">,</span> <span class="n">e</span><span class="p">)</span>
</pre></div>

  </div>

  </header>

  <section id="section-items">
    <h2 class="section-title" id="header-variables">Module variables</h2>
      <div class="item">
      <p id="libagfs.stdout" class="name">var <span class="ident">stdout</span></p>
      
  
  <div class="source_cont">
</div>

      </div>


    <h2 class="section-title" id="header-classes">Classes</h2>
      
      <div class="item">
      <p id="libagfs.agfs" class="name">class <span class="ident">agfs</span></p>
      
  
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs" class="source">
    <div class="codehilite"><pre><span></span><span class="k">class</span> <span class="nc">agfs</span><span class="p">():</span>
    <span class="k">def</span> <span class="fm">__init__</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;&quot;&quot;</span>
<span class="s2">*******************************************************************************</span>
<span class="s2">*AutoGadgetFS: Automated USB testing based on gadgetfs*************************</span>
<span class="s2">*******************************************************************************     </span>
<span class="s2">        &quot;&quot;&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">createdb</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">name</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;create the sqlite table and columns for usblyzer dumps</span>
<span class="sd">        :param name: this receives a name for the database name to be created</span>
<span class="sd">        &quot;&quot;&quot;</span>

        <span class="k">try</span><span class="p">:</span>
            <span class="n">meta</span> <span class="o">=</span> <span class="n">MetaData</span><span class="p">()</span>
            <span class="n">db</span> <span class="o">=</span> <span class="n">create_engine</span><span class="p">(</span><span class="s1">&#39;sqlite:///</span><span class="si">%s</span><span class="s1">.db&#39;</span> <span class="o">%</span><span class="p">(</span><span class="n">name</span><span class="o">.</span><span class="n">strip</span><span class="p">()))</span>
            <span class="n">db</span><span class="o">.</span><span class="n">echo</span> <span class="o">=</span> <span class="bp">False</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">usblyzerdb</span> <span class="o">=</span> <span class="n">Table</span><span class="p">(</span>
            <span class="n">name</span><span class="o">.</span><span class="n">strip</span><span class="p">(),</span>
            <span class="n">meta</span><span class="p">,</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;Type&#39;</span><span class="p">,</span><span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;seq&#39;</span><span class="p">,</span> <span class="n">Integer</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;io&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>


            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;cie&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;Duration&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;DevObjAddr&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;irpaddr&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;RawDataSize&#39;</span><span class="p">,</span> <span class="n">Integer</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;RawData&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;RawBinary&#39;</span><span class="p">,</span><span class="n">String</span><span class="p">),</span>
            <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;replyfrom&#39;</span><span class="p">,</span> <span class="n">Integer</span><span class="p">))</span>
            <span class="n">meta</span><span class="o">.</span><span class="n">create_all</span><span class="p">(</span><span class="n">db</span><span class="p">)</span>
            <span class="k">return</span> <span class="n">db</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">usblyzerdb</span>
        <span class="k">except</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[Error] cannot create db</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">releasedev</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;releases the device and re-attaches the kernel driver&quot;&quot;&quot;</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Releasing the Interface&quot;</span><span class="p">)</span>
        <span class="n">usb</span><span class="o">.</span><span class="n">util</span><span class="o">.</span><span class="n">release_interface</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Attaching the kernel driver&quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">attach_kernel_driver</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Device released!&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">deviceInfo</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;gets the complete info only for any usb connected to the host&quot;&quot;&quot;</span>
        <span class="n">getusbs</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">find_all</span><span class="o">=</span><span class="bp">True</span><span class="p">)</span>
        <span class="n">devices</span> <span class="o">=</span> <span class="nb">dict</span><span class="p">(</span><span class="nb">enumerate</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;:&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;:&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span> <span class="k">for</span> <span class="n">dev</span> <span class="ow">in</span> <span class="n">getusbs</span><span class="p">))</span>
        <span class="k">for</span> <span class="n">key</span><span class="p">,</span> <span class="n">value</span> <span class="ow">in</span> <span class="n">devices</span><span class="o">.</span><span class="n">items</span><span class="p">():</span>
            <span class="k">print</span><span class="p">(</span><span class="n">key</span><span class="p">,</span> <span class="s2">&quot;:&quot;</span><span class="p">,</span> <span class="n">value</span><span class="p">)</span>
        <span class="n">hook</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;---&gt; Select a device: &quot;</span><span class="p">)</span>
        <span class="n">idProd</span><span class="p">,</span> <span class="n">idVen</span> <span class="o">=</span> <span class="n">devices</span><span class="p">[</span><span class="nb">int</span><span class="p">(</span><span class="n">hook</span><span class="p">)]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39;:&#39;</span><span class="p">)[</span><span class="mi">1</span><span class="p">:]</span>
        <span class="n">device</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">idVendor</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="n">idVen</span><span class="p">),</span> <span class="n">idProduct</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="n">idProd</span><span class="p">))</span>
        <span class="k">print</span><span class="p">(</span><span class="n">device</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">deviceInterfaces</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;get all interfaces and endpoints on the device</span>
<span class="sd">        Thanks to the pyusb tutorial&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="k">for</span> <span class="n">cfg</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Configuration Value: &quot;</span><span class="o">+</span><span class="nb">str</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">cfg</span><span class="o">.</span><span class="n">bConfigurationValue</span><span class="p">))</span> <span class="o">+</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
            <span class="k">for</span> <span class="n">intf</span> <span class="ow">in</span> <span class="n">cfg</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span> <span class="o">+=</span> <span class="mi">1</span>
                <span class="k">print</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\t</span><span class="s1">Interface number: &#39;</span> <span class="o">+</span> \
                                 <span class="nb">str</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">intf</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">))</span> <span class="o">+</span> \
                                 <span class="s1">&#39;,Alternate Setting: &#39;</span> <span class="o">+</span> \
                                 <span class="nb">str</span><span class="p">(</span><span class="n">intf</span><span class="o">.</span><span class="n">bAlternateSetting</span><span class="p">)</span> <span class="o">+</span> \
                                 <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
                <span class="k">for</span> <span class="n">ep</span> <span class="ow">in</span> <span class="n">intf</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\t\t</span><span class="s1">Endpoint Address: &#39;</span> <span class="o">+</span> \
                                     <span class="nb">hex</span><span class="p">(</span><span class="n">ep</span><span class="o">.</span><span class="n">bEndpointAddress</span><span class="p">)</span> <span class="o">+</span> \
                                     <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">changeintf</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;will allow you to change the interfaces you use with the device &quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">deviceInterfaces</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">precfg</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Configuration would you like to use: &quot;</span><span class="p">))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Interface would you like to use: &quot;</span><span class="p">))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Alternate setting would you like to use: &quot;</span><span class="p">))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">epin</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint IN would you like to use:[0x??] &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">epout</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint OUT would you like to use:[0x??] &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">is_kernel_driver_active</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">):</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">detach_kernel_driver</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">)</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Kernel driver detached from interface&quot;</span><span class="p">)</span>
            <span class="k">else</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Kernel driver not detached from interface!!!!&quot;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">set_configuration</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">precfg</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">get_active_configuration</span><span class="p">()</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="p">[(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span><span class="p">)]</span>
            <span class="n">usb</span><span class="o">.</span><span class="n">util</span><span class="o">.</span><span class="n">claim_interface</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">)</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Something went wrong while changing the interface</span><span class="se">\n</span><span class="s2">Error: &quot;</span><span class="p">,</span> <span class="n">e</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">findSelect</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;find your device and select it&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">getusbs</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">find_all</span><span class="o">=</span><span class="bp">True</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">devices</span> <span class="o">=</span> <span class="nb">dict</span><span class="p">(</span><span class="nb">enumerate</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;:&quot;</span><span class="o">+</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;:&quot;</span><span class="o">+</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span> <span class="k">for</span> <span class="n">dev</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">getusbs</span><span class="p">))</span>
        <span class="k">for</span> <span class="n">key</span><span class="p">,</span><span class="n">value</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">devices</span><span class="o">.</span><span class="n">items</span><span class="p">():</span>
            <span class="k">print</span><span class="p">(</span><span class="n">key</span><span class="p">,</span><span class="s2">&quot;:&quot;</span><span class="p">,</span><span class="n">value</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">hook</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;---&gt; Select a device: &quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">idProd</span><span class="p">,</span><span class="bp">self</span><span class="o">.</span><span class="n">idVen</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">devices</span><span class="p">[</span><span class="nb">int</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">hook</span><span class="p">)]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39;:&#39;</span><span class="p">)[</span><span class="mi">1</span><span class="p">:]</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">device</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">idVendor</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">idVen</span><span class="p">),</span><span class="n">idProduct</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">idProd</span><span class="p">))</span>
        <span class="k">print</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">))</span>
        <span class="n">detachKernel</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;do you want to detach the device from it&#39;s kernel driver: [y/n] &quot;</span><span class="p">))</span>
        <span class="k">if</span> <span class="n">detachKernel</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="sd">&quot;&quot;&quot;https://stackoverflow.com/questions/23203563/pyusb-device-claimed-detach-kernel-driver-return-entity-not-found&quot;&quot;&quot;</span>
                <span class="n">confer</span> <span class="o">=</span> <span class="mi">1</span>
                <span class="k">for</span> <span class="n">configurations</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Disabling Interfaces on configuration: </span><span class="si">%d</span><span class="s2">&quot;</span> <span class="o">%</span><span class="n">confer</span><span class="p">)</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Disabling interfaces :</span><span class="se">\n\t</span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span><span class="n">configurations</span><span class="o">.</span><span class="n">bNumInterfaces</span><span class="p">)</span>
                    <span class="k">for</span> <span class="n">inter</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">configurations</span><span class="o">.</span><span class="n">bNumInterfaces</span><span class="o">+</span><span class="mi">1</span><span class="p">):</span>
                        <span class="k">try</span><span class="p">:</span>
                            <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">is_kernel_driver_active</span><span class="p">(</span><span class="n">inter</span><span class="p">):</span>
                                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">detach_kernel_driver</span><span class="p">(</span><span class="n">inter</span><span class="p">)</span>
                                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Disabled interface: </span><span class="si">%d</span><span class="s2">&quot;</span> <span class="o">%</span><span class="n">inter</span><span class="p">)</span>
                        <span class="k">except</span><span class="p">:</span>
                            <span class="k">pass</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Kernel driver detached&quot;</span><span class="p">)</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">set_configuration</span><span class="p">()</span>
            <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Failed to detach the kernel driver from the interfaces.&quot;</span><span class="p">,</span><span class="n">e</span> <span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">deviceInterfaces</span><span class="p">()</span>
            <span class="k">if</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Do you want to reset the device? [y/n]: &quot;</span><span class="p">)</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">reset</span><span class="p">()</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">precfg</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Configuration would you like to use: &quot;</span><span class="p">))</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">get_active_configuration</span><span class="p">()</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Interface would you like to use: &quot;</span><span class="p">))</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Alternate setting would you like to use: &quot;</span><span class="p">))</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">epin</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint IN would you like to use: &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">epout</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint OUT would you like to use: &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="p">[(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span><span class="p">)]</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">killthread</span> <span class="o">=</span> <span class="mi">0</span>
            <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Couldn&#39;t get device configuration!&quot;</span><span class="p">)</span>

            <span class="n">claim</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Do you want pyUSB to claim the device interface: [y/n] &quot;</span><span class="p">))</span>
            <span class="k">if</span> <span class="n">claim</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
                    <span class="n">usb</span><span class="o">.</span><span class="n">util</span><span class="o">.</span><span class="n">claim_interface</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">)</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Checking HID report retrieval</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
                    <span class="k">print</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span><span class="p">)</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span> <span class="o">=</span> <span class="p">[]</span>
                        <span class="sd">&quot;&quot;&quot;Thanks https://wuffs.org/blog/mouse-adventures-part-5&quot;&quot;&quot;</span>
                        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span><span class="o">+</span><span class="mi">1</span><span class="p">):</span>
                            <span class="k">try</span><span class="p">:</span>
                                <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">binascii</span><span class="o">.</span><span class="n">hexlify</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">ctrl_transfer</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epin</span><span class="p">,</span><span class="mi">6</span><span class="p">,</span><span class="mh">0x2200</span><span class="p">,</span><span class="n">i</span><span class="p">,</span><span class="mh">0x400</span><span class="p">)))</span>
                                <span class="k">print</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">)</span>
                            <span class="k">except</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">USBError</span><span class="p">:</span>
                                <span class="k">pass</span>
                        <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">:</span>
                            <span class="k">print</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">)</span>
                        <span class="k">else</span><span class="p">:</span>
                            <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span> <span class="o">=</span> <span class="p">[]</span>
                    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                        <span class="k">print</span> <span class="p">(</span><span class="n">e</span><span class="p">)</span>
                        <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span> <span class="o">=</span> <span class="p">[]</span>
                        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Couldn&#39;t get a hid report but we have claimed the device.&quot;</span><span class="p">)</span>
        <span class="k">if</span> <span class="nb">type</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span> <span class="ow">is</span> <span class="nb">type</span><span class="p">(</span><span class="bp">None</span><span class="p">):</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span> <span class="o">=</span> <span class="s2">&quot;UnkManufacturer&quot;</span>
        <span class="k">else</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">manufacturer</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span> <span class="o">+</span> <span class="s2">&quot;-&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;-&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;-&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">time</span><span class="p">())</span>
        <span class="n">cloneit</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Do you want to save this device&#39;s information?[y/n]&quot;</span><span class="p">)</span>
        <span class="k">if</span> <span class="n">cloneit</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">clonedev</span><span class="p">()</span>

    <span class="k">def</span> <span class="nf">monInterfaceChng</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">ven</span><span class="p">,</span><span class="n">prod</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;thread in charge of monitoring interfaces for changes</span>
<span class="sd">        :param ven: receives the vendorID of the device</span>
<span class="sd">        :param prod: receives the productID of the device</span>
<span class="sd">        :return: None</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="n">temp</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">)</span>
        <span class="k">while</span> <span class="bp">True</span><span class="p">:</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">monIntKill</span> <span class="o">==</span> <span class="mi">1</span><span class="p">:</span>
                        <span class="k">break</span>
                    <span class="n">device</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">idVendor</span><span class="o">=</span><span class="n">ven</span><span class="p">,</span> <span class="n">idProduct</span><span class="o">=</span><span class="n">prod</span><span class="p">)</span>
                    <span class="k">if</span> <span class="n">temp</span> <span class="o">!=</span> <span class="nb">str</span><span class="p">(</span><span class="n">device</span><span class="p">):</span>
                        <span class="n">temp</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="n">device</span><span class="p">)</span>
                        <span class="n">stdout</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;</span><span class="se">\n</span><span class="s2">Device Interfaces have changed!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
                        <span class="n">stdout</span><span class="o">.</span><span class="n">flush</span><span class="p">()</span>
                    <span class="n">sleep</span><span class="p">(</span><span class="mi">10</span><span class="p">)</span>
                <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">startMonInterfaceChng</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;This method Allows you to monitor a device ever 10 second incase it suddenly changes its configuration.</span>
<span class="sd">        Like when switching and Android phone from MTP to PTP . you&#39;ll get a notification so you can check</span>
<span class="sd">        your inferfaces and adapt to that change using changeintf() method</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Interface monitoring thread has started.&quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntKill</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntThread</span> <span class="o">=</span> <span class="n">threading</span><span class="o">.</span><span class="n">Thread</span><span class="p">(</span><span class="n">target</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">monInterfaceChng</span><span class="p">,</span><span class="n">args</span><span class="o">=</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">,</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">,))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntThread</span><span class="o">.</span><span class="n">start</span><span class="p">()</span>

    <span class="k">def</span> <span class="nf">stopMonInterfaceChang</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;Stops the interface monitor thread&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntKill</span> <span class="o">=</span> <span class="mi">1</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">monIntThread</span><span class="o">.</span><span class="n">join</span><span class="p">()</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Monitoring of interface changes has stopped&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">stopSniffing</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;Kills the sniffing thread&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">killthread</span> <span class="o">=</span> <span class="mi">1</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">readerThread</span><span class="o">.</span><span class="n">join</span><span class="p">()</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Sniffing has stopped successfully!&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">startSniffReadThread</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">endpoint</span><span class="o">=</span><span class="bp">None</span><span class="p">,</span> <span class="n">pts</span><span class="o">=</span><span class="bp">None</span><span class="p">,</span> <span class="n">queue</span><span class="o">=</span><span class="bp">None</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot; This is a thread to continuously read the replies from the device and dependent on what you pass to the method either pts or queue</span>
<span class="sd">       :param endpoint: endpoint address you want to read from</span>
<span class="sd">       :param pts: if you want to read the device without queues and send output to a specific tty</span>
<span class="sd">       :param queue: is you will use the queues for a full proxy between target and host</span>
<span class="sd">       :return: None</span>
<span class="sd">       &quot;&quot;&quot;</span>

        <span class="k">if</span> <span class="n">pts</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span><span class="p">:</span>
            <span class="n">mypts</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Open a new terminal and type &#39;tty&#39; and input the pts number: (/dev/pts/X) &quot;</span><span class="p">)</span>
            <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Press Enter when ready..on </span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="n">mypts</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">readerThread</span> <span class="o">=</span> <span class="n">threading</span><span class="o">.</span><span class="n">Thread</span><span class="p">(</span><span class="n">target</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">sniffdevice</span><span class="p">,</span> <span class="n">args</span><span class="o">=</span><span class="p">(</span><span class="n">endpoint</span><span class="p">,</span> <span class="n">pts</span><span class="p">,</span> <span class="n">queue</span><span class="p">,))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">readerThread</span><span class="o">.</span><span class="n">start</span><span class="p">()</span>

    <span class="k">def</span> <span class="nf">sniffdevice</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">endpoint</span><span class="p">,</span> <span class="n">pts</span><span class="p">,</span> <span class="n">queue</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot; read the communication between the device to hosts</span>
<span class="sd">       :param endpoint: endpoint address you want to read from</span>
<span class="sd">       :param pts: if you want to read the device without queues and send output to a specific tty</span>
<span class="sd">       :param queue: is you will use the queues for a full proxy between target and host</span>
<span class="sd">       :return: None</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">with</span> <span class="nb">open</span><span class="p">(</span><span class="s1">&#39;</span><span class="si">%s</span><span class="s1">&#39;</span><span class="o">%</span><span class="p">(</span><span class="n">pts</span><span class="o">.</span><span class="n">strip</span><span class="p">()),</span> <span class="s1">&#39;w&#39;</span><span class="p">)</span> <span class="k">as</span> <span class="n">ptsx</span><span class="p">:</span>
            <span class="k">while</span> <span class="bp">True</span><span class="p">:</span>
                <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">killthread</span> <span class="o">==</span> <span class="mi">1</span><span class="p">:</span>
                    <span class="n">ptsx</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;Thread Terminated Successfully&quot;</span><span class="p">)</span>
                    <span class="k">break</span>
                <span class="k">try</span><span class="p">:</span>
                        <span class="n">ptsx</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="n">binascii</span><span class="o">.</span><span class="n">hexlify</span><span class="p">(</span><span class="nb">bytearray</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">read</span><span class="p">(</span><span class="n">endpoint</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">)))</span><span class="o">.</span><span class="n">decode</span><span class="p">(</span><span class="s1">&#39;utf-8&#39;</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;</span><span class="se">\r\n</span><span class="s2">&quot;</span><span class="p">)</span>
                        <span class="n">ptsx</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;-----------------^^^FROM DEVICE^^^----------------</span><span class="se">\r\n</span><span class="s2">&quot;</span><span class="p">)</span>
                        <span class="n">sleep</span><span class="p">(</span><span class="mf">0.5</span><span class="p">)</span>
                <span class="k">except</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">USBError</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                    <span class="k">if</span> <span class="n">e</span><span class="o">.</span><span class="n">args</span> <span class="o">==</span> <span class="p">(</span><span class="s1">&#39;Operation timed out</span><span class="se">\r\n</span><span class="s1">&#39;</span><span class="p">,):</span>
                        <span class="k">pass</span>
                    <span class="k">pass</span>

    <span class="k">def</span> <span class="nf">startMITMusbWifi</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">isQconnected</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">startMITMProxyThread</span> <span class="o">=</span> <span class="n">threading</span><span class="o">.</span><span class="n">Thread</span><span class="p">(</span><span class="n">target</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">MITMproxy</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">startMITMProxyThread</span><span class="o">.</span><span class="n">start</span><span class="p">()</span>

    <span class="k">def</span> <span class="nf">stopMITMusbWifi</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">isQconnected</span> <span class="o">=</span> <span class="mi">1</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qconnect2</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qconnect</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">startMITMProxyThread</span><span class="o">.</span><span class="n">join</span><span class="p">()</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;MITM Proxy has now been terminated!&quot;</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">MITMproxyRQueues</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">ch</span><span class="p">,</span> <span class="n">method</span><span class="p">,</span> <span class="n">properties</span><span class="p">,</span> <span class="n">body</span><span class="p">):</span>

        <span class="k">print</span><span class="p">(</span><span class="n">body</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epout</span><span class="p">,</span><span class="n">binascii</span><span class="o">.</span><span class="n">unhexlify</span><span class="p">(</span><span class="n">body</span><span class="p">))</span>
        <span class="c1">#if response:</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qchannel2</span><span class="o">.</span><span class="n">basic_publish</span><span class="p">(</span><span class="n">exchange</span><span class="o">=</span><span class="s1">&#39;agfs&#39;</span><span class="p">,</span> <span class="n">routing_key</span><span class="o">=</span><span class="s1">&#39;tohst&#39;</span><span class="p">,</span>
                                     <span class="n">body</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">read</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epin</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">))</span>
        <span class="n">ch</span><span class="o">.</span><span class="n">basic_ack</span><span class="p">(</span><span class="n">delivery_tag</span><span class="o">=</span><span class="n">method</span><span class="o">.</span><span class="n">delivery_tag</span><span class="p">)</span>


    <span class="k">def</span> <span class="nf">MITMproxy</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qcreds</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">PlainCredentials</span><span class="p">(</span><span class="s1">&#39;autogfs&#39;</span><span class="p">,</span> <span class="s1">&#39;usb4ever&#39;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">ConnectionParameters</span><span class="p">(</span><span class="s1">&#39;localhost&#39;</span><span class="p">,</span> <span class="mi">5672</span><span class="p">,</span> <span class="s1">&#39;/&#39;</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">qcreds</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qconnect</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">BlockingConnection</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">qconnect</span><span class="o">.</span><span class="n">channel</span><span class="p">()</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span><span class="o">.</span><span class="n">basic_qos</span><span class="p">(</span><span class="n">prefetch_count</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span><span class="o">.</span><span class="n">basic_consume</span><span class="p">(</span><span class="n">on_message_callback</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">MITMproxyRQueues</span><span class="p">,</span> <span class="n">queue</span><span class="o">=</span><span class="s1">&#39;todevice&#39;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qcreds2</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">PlainCredentials</span><span class="p">(</span><span class="s1">&#39;autogfs&#39;</span><span class="p">,</span> <span class="s1">&#39;usb4ever&#39;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams2</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">ConnectionParameters</span><span class="p">(</span><span class="s1">&#39;localhost&#39;</span><span class="p">,</span> <span class="mi">5672</span><span class="p">,</span> <span class="s1">&#39;/&#39;</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">qcreds2</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qconnect2</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">BlockingConnection</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams2</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel2</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">qconnect2</span><span class="o">.</span><span class="n">channel</span><span class="p">()</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Connected to RabbitMQ, starting consumption!&quot;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Connected to exchange, we can send to host!&quot;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span><span class="o">.</span><span class="n">start_consuming</span><span class="p">()</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;MITM Proxy stopped!&quot;</span><span class="p">)</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">devWrite</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">endpoint</span><span class="p">,</span><span class="n">payload</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;To use this with a method you would write make sure to run the startSniffReadThread() method first so you can monitor</span>
<span class="sd">        responses&quot;&quot;&quot;</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="n">endpoint</span><span class="p">,</span><span class="n">payload</span><span class="p">)</span>

<span class="c1">#need cleanup i dont like how the mesages are sent</span>
    <span class="k">def</span> <span class="nf">replaymsgs</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">direction</span><span class="o">=</span><span class="bp">None</span><span class="p">,</span> <span class="n">sequence</span><span class="o">=</span><span class="bp">None</span> <span class="p">,</span> <span class="n">message</span><span class="o">=</span><span class="bp">None</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;This method searches the USBLyzer parsed database and give you the option replay a message or all messages from host to device</span>
<span class="sd">        :param direction: in or out</span>
<span class="sd">        :param sequence: the sequence number you would like to select to reply</span>
<span class="sd">        :param message: will allow you to send your selected message</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="n">count</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">:</span>
                <span class="k">if</span> <span class="n">sequence</span> <span class="ow">is</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">direction</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">message</span> <span class="ow">is</span> <span class="bp">None</span><span class="p">:</span>
                    <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="s1">&#39;select RawBinary from &quot;</span><span class="si">%s</span><span class="s1">&quot; where io=&quot;</span><span class="si">%s</span><span class="s1">&quot;&#39;</span><span class="o">%</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">,</span><span class="n">direction</span><span class="p">))</span><span class="o">.</span><span class="n">fetchall</span><span class="p">()</span>
                    <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span><span class="p">:</span>
                                <span class="n">count</span> <span class="o">+=</span> <span class="mi">1</span>
                                <span class="k">try</span><span class="p">:</span>
                                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">] ++++++++++v TO DEVICE v+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                                    <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epout</span><span class="p">,</span> <span class="n">i</span><span class="p">[</span><span class="mi">0</span><span class="p">],</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">)</span>
                                    <span class="k">print</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="mi">0</span><span class="p">])</span>
                                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">]++++++++++^ TO DEVICE ^+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                                    <span class="n">sleep</span><span class="p">(</span><span class="mf">0.5</span><span class="p">)</span>
                                <span class="k">except</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">USBError</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">] ++++++++++v TO DEVICE v+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                                    <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>
                                    <span class="k">if</span> <span class="n">e</span><span class="o">.</span><span class="n">args</span> <span class="o">==</span> <span class="p">(</span><span class="s1">&#39;Operation timed out&#39;</span><span class="p">,):</span>
                                        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;timedout</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
                                        <span class="k">continue</span>
                                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">]++++++++++^ TO DEVICE ^+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                <span class="k">elif</span> <span class="n">sequence</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">direction</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">message</span> <span class="ow">is</span> <span class="bp">None</span><span class="p">:</span>
                    <span class="n">count</span> <span class="o">+=</span> <span class="mi">1</span>
                    <span class="c1">#Not implemented yet</span>
                    <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="s1">&#39;select RawBinary from &quot;</span><span class="si">%s</span><span class="s1">&quot; where io=&quot;</span><span class="si">%s</span><span class="s1">&quot; and seq=</span><span class="si">%d</span><span class="s1">&#39;</span> <span class="o">%</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">,</span> <span class="n">direction</span><span class="p">,</span><span class="n">sequence</span><span class="p">))</span><span class="o">.</span><span class="n">fetchall</span><span class="p">()</span>
                    <span class="n">pprint</span><span class="o">.</span><span class="n">pprint</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span><span class="p">[</span><span class="mi">0</span><span class="p">][</span><span class="mi">0</span><span class="p">])</span>
                <span class="k">elif</span> <span class="n">message</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Sending your custom message.&quot;</span><span class="p">)</span>
                    <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epout</span><span class="p">,</span> <span class="n">message</span><span class="p">)</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Can&#39;t find messages with your search</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>


    <span class="k">def</span> <span class="nf">searchmsgs</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;</span>
<span class="sd">        This method allows you to search and select all messages for a pattern</span>

<span class="sd">        this method does not return anything</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="n">_cols</span> <span class="o">=</span> <span class="n">inspect</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbObj</span><span class="p">)</span>
        <span class="n">_coldict</span> <span class="o">=</span> <span class="p">{}</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">_names</span><span class="o">=</span> <span class="n">_cols</span><span class="o">.</span><span class="n">get_columns</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;id-&gt;Column&quot;</span><span class="p">)</span>
        <span class="k">for</span> <span class="n">i</span><span class="p">,</span><span class="n">j</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">_names</span><span class="p">):</span>
            <span class="n">_coldict</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">j</span><span class="p">[</span><span class="s1">&#39;name&#39;</span><span class="p">]</span>
        <span class="n">pprint</span><span class="o">.</span><span class="n">pprint</span><span class="p">(</span><span class="n">_coldict</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">colSelection</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Search in which column id: &quot;</span><span class="p">))</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">searcher</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Enter search text: &quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="s1">&#39;select * from &quot;</span><span class="si">%s</span><span class="s1">&quot; where </span><span class="si">%s</span><span class="s1"> like &quot;</span><span class="si">%%%s%%</span><span class="s1">&quot;&#39;</span>\
                                                     <span class="o">%</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">,</span> <span class="n">_coldict</span><span class="p">[</span><span class="bp">self</span><span class="o">.</span><span class="n">colSelection</span><span class="p">],</span> <span class="bp">self</span><span class="o">.</span><span class="n">searcher</span><span class="p">))</span><span class="o">.</span><span class="n">fetchall</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span> <span class="o">=</span> <span class="p">{}</span>
        <span class="k">for</span> <span class="n">i</span><span class="p">,</span><span class="n">j</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span><span class="p">):</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">j</span>
        <span class="n">pprint</span><span class="o">.</span><span class="n">pprint</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">msgSelected</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span><span class="p">[</span><span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Which message id to select: &quot;</span><span class="p">))]</span>
        <span class="k">print</span> <span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">msgSelected</span><span class="p">)</span>


    <span class="k">def</span> <span class="nf">usblyzerparse</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">dbname</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;This method will parse your xml exported from usblyzer and then import them into a database</span>

<span class="sd">        :param dbname: this parameter is used to create a sqlite database in the folder ./databases with the specified name passed.</span>

<span class="sd">        this method returns nothing</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">dbname</span> <span class="o">=</span> <span class="s2">&quot;databases/&quot;</span><span class="o">+</span><span class="n">dbname</span><span class="o">+</span><span class="s2">&quot;_&quot;</span><span class="o">+</span><span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Creating Tables&quot;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">dbObj</span><span class="p">,</span><span class="n">_table</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">createdb</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">connection</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">dbObj</span><span class="o">.</span><span class="n">connect</span><span class="p">()</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">transaction</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">begin</span><span class="p">()</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">xmlfile</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Enter  Path to USBlyzer xml dump: &quot;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Parsing the file..&quot;</span><span class="p">)</span>
            <span class="k">with</span> <span class="nb">open</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">xmlfile</span><span class="p">)</span> <span class="k">as</span> <span class="n">fd</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">xmlobj</span> <span class="o">=</span> <span class="n">xmltodict</span><span class="o">.</span><span class="n">parse</span><span class="p">(</span><span class="n">fd</span><span class="o">.</span><span class="n">read</span><span class="p">())</span>
            <span class="k">print</span> <span class="p">(</span><span class="s2">&quot;Inserting into database..&quot;</span><span class="p">)</span>
            <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">xmlobj</span><span class="p">[</span><span class="s1">&#39;USBlyzerXmlReport&#39;</span><span class="p">][</span><span class="s1">&#39;Items&#39;</span><span class="p">][</span><span class="s1">&#39;Item&#39;</span><span class="p">]:</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_type</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;Type&#39;</span><span class="p">]</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_type</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_duration</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;Duration&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39; &#39;</span><span class="p">)[</span><span class="mi">0</span><span class="p">]</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_duration</span> <span class="o">=</span> <span class="s1">&#39;0.0&#39;</span>
                    <span class="k">if</span> <span class="s2">&quot;-&quot;</span> <span class="ow">in</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;Seq&#39;</span><span class="p">]:</span>
                        <span class="n">_seq</span><span class="p">,</span> <span class="n">_replyfrom</span>  <span class="o">=</span> <span class="nb">map</span><span class="p">(</span><span class="nb">int</span><span class="p">,</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;Seq&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s2">&quot;-&quot;</span><span class="p">))</span>
                    <span class="k">else</span><span class="p">:</span>
                        <span class="n">_seq</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;Seq&#39;</span><span class="p">])</span> <span class="c1">#seq</span>
                        <span class="n">_replyfrom</span> <span class="o">=</span> <span class="mi">0</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_io</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;IO&#39;</span><span class="p">]</span> <span class="c1">#IO</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_io</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_cie</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;CIE&#39;</span><span class="p">]</span> <span class="c1">#CIE</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_cie</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_devObj</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;DevObjAddr&#39;</span><span class="p">]</span> <span class="c1">#devobjaddr</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_devObj</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_irpAddr</span><span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;IrpAddr&#39;</span><span class="p">]</span>  <span class="c1"># irpaddr</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_irpAddr</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="n">_mSize</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;RawDataSize&#39;</span><span class="p">])</span> <span class="c1"># raw size</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="n">_mSize</span> <span class="o">=</span> <span class="mi">0</span>
                    <span class="k">try</span><span class="p">:</span>
                       <span class="n">_mData</span> <span class="o">=</span> <span class="s1">&#39;&#39;</span><span class="o">.</span><span class="n">join</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;RawData&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">split</span><span class="p">())</span>
                       <span class="n">_mDataAscii</span> <span class="o">=</span> <span class="n">binascii</span><span class="o">.</span><span class="n">unhexlify</span><span class="p">(</span><span class="n">_mData</span><span class="p">)</span>
                    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                        <span class="n">_mData</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                        <span class="n">_mDataAscii</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="k">try</span><span class="p">:</span>
                            <span class="n">_insert</span> <span class="o">=</span> <span class="n">_table</span><span class="o">.</span><span class="n">insert</span><span class="p">()</span><span class="o">.</span><span class="n">values</span><span class="p">(</span>
                                <span class="n">Type</span> <span class="o">=</span> <span class="n">_type</span><span class="p">,</span>
                                <span class="n">seq</span><span class="o">=</span><span class="n">_seq</span><span class="p">,</span>
                                <span class="n">io</span><span class="o">=</span><span class="n">_io</span><span class="p">,</span>
                                <span class="n">cie</span><span class="o">=</span><span class="n">_cie</span><span class="p">,</span>
                                <span class="n">Duration</span><span class="o">=</span><span class="n">_duration</span><span class="p">,</span>
                                <span class="n">DevObjAddr</span> <span class="o">=</span><span class="n">_devObj</span><span class="p">,</span>
                                <span class="n">irpaddr</span><span class="o">=</span><span class="n">_irpAddr</span><span class="p">,</span>
                                <span class="n">RawDataSize</span> <span class="o">=</span> <span class="n">_mSize</span><span class="p">,</span>
                                <span class="n">RawData</span> <span class="o">=</span><span class="n">_mData</span><span class="p">,</span>
                                <span class="n">RawBinary</span> <span class="o">=</span> <span class="n">_mDataAscii</span><span class="p">,</span>
                                <span class="n">replyfrom</span> <span class="o">=</span><span class="n">_replyfrom</span><span class="p">)</span>
                            <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="n">_insert</span><span class="p">)</span>
                    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;unable to insert data into database!&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>
                        <span class="k">break</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">transaction</span><span class="o">.</span><span class="n">commit</span><span class="p">()</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Unable to create or parse!&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>


    <span class="k">def</span> <span class="nf">clonedev</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot;</span>
<span class="sd">        This method does not need any parameters it only saves a backup of the device incase you need to share it or use it later.</span>
<span class="sd">        saves the device information in the ./clones/ directory.</span>

<span class="sd">        The best option is to allow Agfs to claim the interfaces prior to cloning it as we need to gather more info on the device</span>
<span class="sd">        before we clone it.</span>

<span class="sd">        This method returns nothing.</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span>
            <span class="k">except</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Claim the interfaces before trying to clone the device. We need some info&quot;</span><span class="p">)</span>
                <span class="k">return</span> <span class="s2">&quot;Cloning Failed&quot;</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bmAttributes</span>
            <span class="k">except</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Claim the interfaces before trying to clone the device. We need some info&quot;</span><span class="p">)</span>
                <span class="k">return</span> <span class="s2">&quot;Cloning Failed&quot;</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bMaxPower</span>
            <span class="k">except</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Claim the interfaces before trying to clone the device. We need some info&quot;</span><span class="p">)</span>
                <span class="k">return</span> <span class="s2">&quot;Cloning Failed&quot;</span>
            <span class="n">cloner</span> <span class="o">=</span> <span class="nb">open</span><span class="p">(</span><span class="s2">&quot;clones/</span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span><span class="p">,</span> <span class="s1">&#39;w&#39;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;setting up: </span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Creating backup of device</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">devJson</span> <span class="o">=</span> <span class="n">json</span><span class="o">.</span><span class="n">dumps</span><span class="p">({</span><span class="s2">&quot;idVen&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">),</span>\
                                  <span class="s2">&quot;idProd&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">),</span>\
                                  <span class="s2">&quot;manufacturer&quot;</span><span class="p">:</span><span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">,</span>\
                                  <span class="s2">&quot;bcdDev&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdDevice</span><span class="p">),</span>\
                                  <span class="s2">&quot;bcdUSB&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdUSB</span><span class="p">),</span>\
                                  <span class="s2">&quot;serial&quot;</span><span class="p">:</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">serial_number</span><span class="p">,</span>\
                                  <span class="s2">&quot;bDevClass&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceClass</span><span class="p">),</span>\
                                  <span class="s2">&quot;bDevSubClass&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceSubClass</span><span class="p">),</span>\
                                  <span class="s2">&quot;protocol&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceProtocol</span><span class="p">),</span>\
                                  <span class="s2">&quot;MaxPacketSize&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">),</span>\
                                  <span class="s2">&quot;hidreport&quot;</span><span class="p">:</span><span class="s1">&#39;,&#39;</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">i</span><span class="o">.</span><span class="n">decode</span><span class="p">(</span><span class="s1">&#39;utf-8&#39;</span><span class="p">)</span> <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">]),</span>\
                                  <span class="s2">&quot;bmAttributes&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bmAttributes</span><span class="p">),</span>\
                                  <span class="s2">&quot;MaxPower&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bMaxPower</span><span class="p">),</span>
                                  <span class="s2">&quot;product&quot;</span><span class="p">:</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">product</span><span class="p">})</span>
            <span class="n">cloner</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devJson</span><span class="p">)</span>
            <span class="n">cloner</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\n</span><span class="s1">++++++</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
            <span class="n">cloner</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;</span><span class="se">\n\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;- Done: Device settings copied to file.</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">cloner</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Cannot clone the device!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>

    <span class="k">def</span> <span class="nf">setupGadgetFS</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
        <span class="sd">&quot;&quot;&quot; setup variables for gadgetFS : Linux Only, on Raspberry Pi Zero best option</span>
<span class="sd">        This method does not require any parameters.</span>
<span class="sd">        calling this method creates a bash script file inside the directory ./gadgetscripts/ which can then be pushed</span>
<span class="sd">        and executed on the pi Zero to emulate the device being tested.</span>

<span class="sd">        This method returns nothing.</span>
<span class="sd">        &quot;&quot;&quot;</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="n">agfsscr</span> <span class="o">=</span> <span class="nb">open</span><span class="p">(</span><span class="s2">&quot;gadgetscripts/&quot;</span><span class="o">+</span><span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span><span class="o">+</span><span class="s2">&quot;.sh&quot;</span><span class="p">,</span><span class="s1">&#39;w&#39;</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;setting up: &quot;</span><span class="o">+</span><span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Aquiring info about the device for Gadetfs</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">idVen</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span>
            <span class="n">idProd</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span>
            <span class="n">manufacturer</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span>
            <span class="n">bcdDev</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdDevice</span><span class="p">)</span>
            <span class="n">bcdUSB</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdUSB</span><span class="p">)</span>
            <span class="n">serial</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">serial_number</span>
            <span class="sd">&quot;&quot;&quot;http://irq5.io/2016/12/22/raspberry-pi-zero-as-multiple-usb-gadgets/&quot;&quot;&quot;</span>
            <span class="n">windows</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;are you going to configure this gadget to work with windows [y/n] ?&quot;</span><span class="p">)</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span>
            <span class="k">if</span> <span class="n">windows</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
                <span class="n">bDevClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="mh">0xEF</span><span class="p">)</span>
                <span class="n">bDevSubClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="mh">0x02</span><span class="p">)</span>
                <span class="n">protocol</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="mh">0x01</span><span class="p">)</span>
            <span class="k">else</span><span class="p">:</span>
                <span class="n">bDevClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceClass</span><span class="p">)</span>
                <span class="n">bDevSubClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceSubClass</span><span class="p">)</span>
                <span class="n">protocol</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceProtocol</span><span class="p">)</span>
            <span class="n">MaxPacketSize</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">)</span>
            <span class="k">if</span> <span class="nb">len</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">)</span> <span class="o">!=</span> <span class="mi">0</span><span class="p">:</span>
                <span class="k">for</span> <span class="n">i</span><span class="p">,</span><span class="n">j</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">):</span>
                    <span class="k">print</span><span class="p">(</span><span class="n">i</span><span class="p">,</span><span class="s2">&quot;] &quot;</span><span class="p">,</span><span class="n">j</span><span class="p">)</span>
                <span class="n">hidq</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Which report would you like to use? &quot;</span><span class="p">))</span>
                <span class="n">hidreport</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">[</span><span class="n">hidq</span><span class="p">]</span>
            <span class="k">else</span><span class="p">:</span>
                <span class="n">hidreport</span><span class="o">=</span><span class="s1">&#39;&#39;</span><span class="o">.</span><span class="n">encode</span><span class="p">(</span><span class="s1">&#39;utf-8&#39;</span><span class="p">)</span>
            <span class="n">bmAttributes</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bmAttributes</span><span class="p">)</span>
            <span class="n">MaxPower</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bMaxPower</span><span class="p">)</span>
            <span class="n">product</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">product</span>
            <span class="n">basedir</span> <span class="o">=</span> <span class="s2">&quot;/sys/kernel/config/usb_gadget&quot;</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;- Creating Bash script!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;#!/bin/bash</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;rmmod g_serial</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;modprobe libcomposite</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;cd /sys/kernel/config/usb_gadget/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir g &amp;&amp; cd g</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir -p /sys/kernel/config/usb_gadget/g/strings/0x409/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir -p /sys/kernel/config/usb_gadget/g/functions/hid.usb0/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir -p /sys/kernel/config/usb_gadget/g/configs/c.1/strings/0x409/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/idVendor</span><span class="se">\n</span><span class="s2">&quot;</span><span class="o">%</span><span class="p">(</span><span class="n">idVen</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/idProduct</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">idProd</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bcdDevice</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bcdDev</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bcdUSB</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bcdUSB</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bDeviceClass</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bDevClass</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bDeviceSubClass</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bDevSubClass</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bDeviceProtocol</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">protocol</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bMaxPacketSize0</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">MaxPacketSize</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/strings/0x409/serialnumber</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">serial</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/strings/0x409/manufacturer</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">manufacturer</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/strings/0x409/product</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">product</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/configs/c.1/MaxPower</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">MaxPower</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/configs/c.1/bmAttributes</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bmAttributes</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;Default Configuration&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/configs/c.1/strings/0x409/configuration</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span><span class="p">(</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/protocol</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span><span class="p">(</span><span class="n">protocol</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/report_length</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">hidreport</span><span class="p">),</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/subclass</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bDevSubClass</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; | xxd -r -ps &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/report_desc</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">hidreport</span><span class="o">.</span><span class="n">decode</span><span class="p">(</span><span class="s2">&quot;utf-8&quot;</span><span class="p">)</span> <span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;ln -s </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0 </span><span class="si">%s</span><span class="s2">/g/configs/c.1</span><span class="se">\n</span><span class="s2">&quot;</span><span class="o">%</span><span class="p">(</span><span class="n">basedir</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;udevadm settle -t 5 || :</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;ls /sys/class/udc/ &gt; </span><span class="si">%s</span><span class="s2">/g/UDC</span><span class="se">\n</span><span class="s2">&quot;</span><span class="o">%</span><span class="p">(</span><span class="n">basedir</span><span class="p">))</span>
            <span class="n">agfsscr</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;- Done wrote bash script. Try testing your gadget</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;You need to call FindSelect() then clonedev() method method prior to setting up GadgetFS&quot;</span><span class="p">,</span> <span class="n">e</span><span class="p">)</span>
</pre></div>

  </div>
</div>


      <div class="class">
          <h3>Ancestors (in MRO)</h3>
          <ul class="class_list">
          <li><a href="#libagfs.agfs">agfs</a></li>
          <li>builtins.object</li>
          </ul>
          <h3>Static methods</h3>
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.__init__">
    <p>def <span class="ident">__init__</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>Initialize self.  See help(type(self)) for accurate signature.</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.__init__', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.__init__" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="fm">__init__</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;&quot;&quot;</span>
<span class="s2">***************************************************************************</span>
<span class="s2">oGadgetFS: Automated USB testing based on gadgetfs*************************</span>
<span class="s2">***************************************************************************     </span>
<span class="s2">    &quot;&quot;&quot;</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.MITMproxy">
    <p>def <span class="ident">MITMproxy</span>(</p><p>self)</p>
    </div>
    

    
  
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.MITMproxy', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.MITMproxy" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">MITMproxy</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="k">try</span><span class="p">:</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qcreds</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">PlainCredentials</span><span class="p">(</span><span class="s1">&#39;autogfs&#39;</span><span class="p">,</span> <span class="s1">&#39;usb4ever&#39;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">ConnectionParameters</span><span class="p">(</span><span class="s1">&#39;localhost&#39;</span><span class="p">,</span> <span class="mi">5672</span><span class="p">,</span> <span class="s1">&#39;/&#39;</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">qcreds</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qconnect</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">BlockingConnection</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">qconnect</span><span class="o">.</span><span class="n">channel</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span><span class="o">.</span><span class="n">basic_qos</span><span class="p">(</span><span class="n">prefetch_count</span><span class="o">=</span><span class="mi">1</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span><span class="o">.</span><span class="n">basic_consume</span><span class="p">(</span><span class="n">on_message_callback</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">MITMproxyRQueues</span><span class="p">,</span> <span class="n">queue</span><span class="o">=</span><span class="s1">&#39;todevice&#39;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qcreds2</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">PlainCredentials</span><span class="p">(</span><span class="s1">&#39;autogfs&#39;</span><span class="p">,</span> <span class="s1">&#39;usb4ever&#39;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams2</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">ConnectionParameters</span><span class="p">(</span><span class="s1">&#39;localhost&#39;</span><span class="p">,</span> <span class="mi">5672</span><span class="p">,</span> <span class="s1">&#39;/&#39;</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">qcreds2</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qconnect2</span> <span class="o">=</span> <span class="n">pika</span><span class="o">.</span><span class="n">BlockingConnection</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">qpikaparams2</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qchannel2</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">qconnect2</span><span class="o">.</span><span class="n">channel</span><span class="p">()</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Connected to RabbitMQ, starting consumption!&quot;</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Connected to exchange, we can send to host!&quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">qchannel</span><span class="o">.</span><span class="n">start_consuming</span><span class="p">()</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;MITM Proxy stopped!&quot;</span><span class="p">)</span>
    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
        <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.MITMproxyRQueues">
    <p>def <span class="ident">MITMproxyRQueues</span>(</p><p>self, ch, method, properties, body)</p>
    </div>
    

    
  
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.MITMproxyRQueues', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.MITMproxyRQueues" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">MITMproxyRQueues</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">ch</span><span class="p">,</span> <span class="n">method</span><span class="p">,</span> <span class="n">properties</span><span class="p">,</span> <span class="n">body</span><span class="p">):</span>
    <span class="k">print</span><span class="p">(</span><span class="n">body</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epout</span><span class="p">,</span><span class="n">binascii</span><span class="o">.</span><span class="n">unhexlify</span><span class="p">(</span><span class="n">body</span><span class="p">))</span>
    <span class="c1">#if response:</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">qchannel2</span><span class="o">.</span><span class="n">basic_publish</span><span class="p">(</span><span class="n">exchange</span><span class="o">=</span><span class="s1">&#39;agfs&#39;</span><span class="p">,</span> <span class="n">routing_key</span><span class="o">=</span><span class="s1">&#39;tohst&#39;</span><span class="p">,</span>
                                 <span class="n">body</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">read</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epin</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">))</span>
    <span class="n">ch</span><span class="o">.</span><span class="n">basic_ack</span><span class="p">(</span><span class="n">delivery_tag</span><span class="o">=</span><span class="n">method</span><span class="o">.</span><span class="n">delivery_tag</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.changeintf">
    <p>def <span class="ident">changeintf</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>will allow you to change the interfaces you use with the device</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.changeintf', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.changeintf" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">changeintf</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;will allow you to change the interfaces you use with the device &quot;&quot;&quot;</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">deviceInterfaces</span><span class="p">()</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">precfg</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Configuration would you like to use: &quot;</span><span class="p">))</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Interface would you like to use: &quot;</span><span class="p">))</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Alternate setting would you like to use: &quot;</span><span class="p">))</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">epin</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint IN would you like to use:[0x??] &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">epout</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint OUT would you like to use:[0x??] &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
    <span class="k">try</span><span class="p">:</span>
        <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">is_kernel_driver_active</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">):</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">detach_kernel_driver</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Kernel driver detached from interface&quot;</span><span class="p">)</span>
        <span class="k">else</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Kernel driver not detached from interface!!!!&quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">set_configuration</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">precfg</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">get_active_configuration</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="p">[(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span><span class="p">)]</span>
        <span class="n">usb</span><span class="o">.</span><span class="n">util</span><span class="o">.</span><span class="n">claim_interface</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">)</span>
    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Something went wrong while changing the interface</span><span class="se">\n</span><span class="s2">Error: &quot;</span><span class="p">,</span> <span class="n">e</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.clonedev">
    <p>def <span class="ident">clonedev</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>This method does not need any parameters it only saves a backup of the device incase you need to share it or use it later.
saves the device information in the ./clones/ directory.</p>
<p>The best option is to allow Agfs to claim the interfaces prior to cloning it as we need to gather more info on the device
before we clone it.</p>
<p>This method returns nothing.</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.clonedev', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.clonedev" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">clonedev</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;</span>
<span class="sd">    This method does not need any parameters it only saves a backup of the device incase you need to share it or use it later.</span>
<span class="sd">    saves the device information in the ./clones/ directory.</span>
<span class="sd">    The best option is to allow Agfs to claim the interfaces prior to cloning it as we need to gather more info on the device</span>
<span class="sd">    before we clone it.</span>
<span class="sd">    This method returns nothing.</span>
<span class="sd">    &quot;&quot;&quot;</span>
    <span class="k">try</span><span class="p">:</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span>
        <span class="k">except</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Claim the interfaces before trying to clone the device. We need some info&quot;</span><span class="p">)</span>
            <span class="k">return</span> <span class="s2">&quot;Cloning Failed&quot;</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bmAttributes</span>
        <span class="k">except</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Claim the interfaces before trying to clone the device. We need some info&quot;</span><span class="p">)</span>
            <span class="k">return</span> <span class="s2">&quot;Cloning Failed&quot;</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bMaxPower</span>
        <span class="k">except</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Claim the interfaces before trying to clone the device. We need some info&quot;</span><span class="p">)</span>
            <span class="k">return</span> <span class="s2">&quot;Cloning Failed&quot;</span>
        <span class="n">cloner</span> <span class="o">=</span> <span class="nb">open</span><span class="p">(</span><span class="s2">&quot;clones/</span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span><span class="p">,</span> <span class="s1">&#39;w&#39;</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;setting up: </span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Creating backup of device</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">devJson</span> <span class="o">=</span> <span class="n">json</span><span class="o">.</span><span class="n">dumps</span><span class="p">({</span><span class="s2">&quot;idVen&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">),</span>\
                              <span class="s2">&quot;idProd&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">),</span>\
                              <span class="s2">&quot;manufacturer&quot;</span><span class="p">:</span><span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">,</span>\
                              <span class="s2">&quot;bcdDev&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdDevice</span><span class="p">),</span>\
                              <span class="s2">&quot;bcdUSB&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdUSB</span><span class="p">),</span>\
                              <span class="s2">&quot;serial&quot;</span><span class="p">:</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">serial_number</span><span class="p">,</span>\
                              <span class="s2">&quot;bDevClass&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceClass</span><span class="p">),</span>\
                              <span class="s2">&quot;bDevSubClass&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceSubClass</span><span class="p">),</span>\
                              <span class="s2">&quot;protocol&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceProtocol</span><span class="p">),</span>\
                              <span class="s2">&quot;MaxPacketSize&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">),</span>\
                              <span class="s2">&quot;hidreport&quot;</span><span class="p">:</span><span class="s1">&#39;,&#39;</span><span class="o">.</span><span class="n">join</span><span class="p">([</span><span class="n">i</span><span class="o">.</span><span class="n">decode</span><span class="p">(</span><span class="s1">&#39;utf-8&#39;</span><span class="p">)</span> <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">]),</span>\
                              <span class="s2">&quot;bmAttributes&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bmAttributes</span><span class="p">),</span>\
                              <span class="s2">&quot;MaxPower&quot;</span><span class="p">:</span><span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bMaxPower</span><span class="p">),</span>
                              <span class="s2">&quot;product&quot;</span><span class="p">:</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">product</span><span class="p">})</span>
        <span class="n">cloner</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devJson</span><span class="p">)</span>
        <span class="n">cloner</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\n</span><span class="s1">++++++</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
        <span class="n">cloner</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;</span><span class="se">\n\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;- Done: Device settings copied to file.</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">cloner</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Cannot clone the device!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.createdb">
    <p>def <span class="ident">createdb</span>(</p><p>self, name)</p>
    </div>
    

    
  
    <div class="desc"><p>create the sqlite table and columns for usblyzer dumps
:param name: this receives a name for the database name to be created</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.createdb', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.createdb" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">createdb</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">name</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;create the sqlite table and columns for usblyzer dumps</span>
<span class="sd">    :param name: this receives a name for the database name to be created</span>
<span class="sd">    &quot;&quot;&quot;</span>
    <span class="k">try</span><span class="p">:</span>
        <span class="n">meta</span> <span class="o">=</span> <span class="n">MetaData</span><span class="p">()</span>
        <span class="n">db</span> <span class="o">=</span> <span class="n">create_engine</span><span class="p">(</span><span class="s1">&#39;sqlite:///</span><span class="si">%s</span><span class="s1">.db&#39;</span> <span class="o">%</span><span class="p">(</span><span class="n">name</span><span class="o">.</span><span class="n">strip</span><span class="p">()))</span>
        <span class="n">db</span><span class="o">.</span><span class="n">echo</span> <span class="o">=</span> <span class="bp">False</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">usblyzerdb</span> <span class="o">=</span> <span class="n">Table</span><span class="p">(</span>
        <span class="n">name</span><span class="o">.</span><span class="n">strip</span><span class="p">(),</span>
        <span class="n">meta</span><span class="p">,</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;Type&#39;</span><span class="p">,</span><span class="n">String</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;seq&#39;</span><span class="p">,</span> <span class="n">Integer</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;io&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;cie&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;Duration&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;DevObjAddr&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;irpaddr&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;RawDataSize&#39;</span><span class="p">,</span> <span class="n">Integer</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;RawData&#39;</span><span class="p">,</span> <span class="n">String</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;RawBinary&#39;</span><span class="p">,</span><span class="n">String</span><span class="p">),</span>
        <span class="n">Column</span><span class="p">(</span><span class="s1">&#39;replyfrom&#39;</span><span class="p">,</span> <span class="n">Integer</span><span class="p">))</span>
        <span class="n">meta</span><span class="o">.</span><span class="n">create_all</span><span class="p">(</span><span class="n">db</span><span class="p">)</span>
        <span class="k">return</span> <span class="n">db</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">usblyzerdb</span>
    <span class="k">except</span><span class="p">:</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[Error] cannot create db</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.devWrite">
    <p>def <span class="ident">devWrite</span>(</p><p>self, endpoint, payload)</p>
    </div>
    

    
  
    <div class="desc"><p>To use this with a method you would write make sure to run the startSniffReadThread() method first so you can monitor
responses</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.devWrite', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.devWrite" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">devWrite</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">endpoint</span><span class="p">,</span><span class="n">payload</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;To use this with a method you would write make sure to run the startSniffReadThread() method first so you can monitor</span>
<span class="sd">    responses&quot;&quot;&quot;</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="n">endpoint</span><span class="p">,</span><span class="n">payload</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.deviceInfo">
    <p>def <span class="ident">deviceInfo</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>gets the complete info only for any usb connected to the host</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.deviceInfo', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.deviceInfo" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">deviceInfo</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;gets the complete info only for any usb connected to the host&quot;&quot;&quot;</span>
    <span class="n">getusbs</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">find_all</span><span class="o">=</span><span class="bp">True</span><span class="p">)</span>
    <span class="n">devices</span> <span class="o">=</span> <span class="nb">dict</span><span class="p">(</span><span class="nb">enumerate</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;:&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;:&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span> <span class="k">for</span> <span class="n">dev</span> <span class="ow">in</span> <span class="n">getusbs</span><span class="p">))</span>
    <span class="k">for</span> <span class="n">key</span><span class="p">,</span> <span class="n">value</span> <span class="ow">in</span> <span class="n">devices</span><span class="o">.</span><span class="n">items</span><span class="p">():</span>
        <span class="k">print</span><span class="p">(</span><span class="n">key</span><span class="p">,</span> <span class="s2">&quot;:&quot;</span><span class="p">,</span> <span class="n">value</span><span class="p">)</span>
    <span class="n">hook</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;---&gt; Select a device: &quot;</span><span class="p">)</span>
    <span class="n">idProd</span><span class="p">,</span> <span class="n">idVen</span> <span class="o">=</span> <span class="n">devices</span><span class="p">[</span><span class="nb">int</span><span class="p">(</span><span class="n">hook</span><span class="p">)]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39;:&#39;</span><span class="p">)[</span><span class="mi">1</span><span class="p">:]</span>
    <span class="n">device</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">idVendor</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="n">idVen</span><span class="p">),</span> <span class="n">idProduct</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="n">idProd</span><span class="p">))</span>
    <span class="k">print</span><span class="p">(</span><span class="n">device</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.deviceInterfaces">
    <p>def <span class="ident">deviceInterfaces</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>get all interfaces and endpoints on the device
Thanks to the pyusb tutorial</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.deviceInterfaces', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.deviceInterfaces" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">deviceInterfaces</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;get all interfaces and endpoints on the device</span>
<span class="sd">    Thanks to the pyusb tutorial&quot;&quot;&quot;</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span> <span class="o">=</span> <span class="mi">0</span>
    <span class="k">for</span> <span class="n">cfg</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">:</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Configuration Value: &quot;</span><span class="o">+</span><span class="nb">str</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">cfg</span><span class="o">.</span><span class="n">bConfigurationValue</span><span class="p">))</span> <span class="o">+</span> <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
        <span class="k">for</span> <span class="n">intf</span> <span class="ow">in</span> <span class="n">cfg</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span> <span class="o">+=</span> <span class="mi">1</span>
            <span class="k">print</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\t</span><span class="s1">Interface number: &#39;</span> <span class="o">+</span> \
                             <span class="nb">str</span><span class="p">(</span><span class="nb">int</span><span class="p">(</span><span class="n">intf</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">))</span> <span class="o">+</span> \
                             <span class="s1">&#39;,Alternate Setting: &#39;</span> <span class="o">+</span> \
                             <span class="nb">str</span><span class="p">(</span><span class="n">intf</span><span class="o">.</span><span class="n">bAlternateSetting</span><span class="p">)</span> <span class="o">+</span> \
                             <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
            <span class="k">for</span> <span class="n">ep</span> <span class="ow">in</span> <span class="n">intf</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s1">&#39;</span><span class="se">\t\t</span><span class="s1">Endpoint Address: &#39;</span> <span class="o">+</span> \
                                 <span class="nb">hex</span><span class="p">(</span><span class="n">ep</span><span class="o">.</span><span class="n">bEndpointAddress</span><span class="p">)</span> <span class="o">+</span> \
                                 <span class="s1">&#39;</span><span class="se">\n</span><span class="s1">&#39;</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.findSelect">
    <p>def <span class="ident">findSelect</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>find your device and select it</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.findSelect', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.findSelect" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">findSelect</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;find your device and select it&quot;&quot;&quot;</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">getusbs</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">find_all</span><span class="o">=</span><span class="bp">True</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">devices</span> <span class="o">=</span> <span class="nb">dict</span><span class="p">(</span><span class="nb">enumerate</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;:&quot;</span><span class="o">+</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;:&quot;</span><span class="o">+</span><span class="nb">str</span><span class="p">(</span><span class="n">dev</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span> <span class="k">for</span> <span class="n">dev</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">getusbs</span><span class="p">))</span>
    <span class="k">for</span> <span class="n">key</span><span class="p">,</span><span class="n">value</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">devices</span><span class="o">.</span><span class="n">items</span><span class="p">():</span>
        <span class="k">print</span><span class="p">(</span><span class="n">key</span><span class="p">,</span><span class="s2">&quot;:&quot;</span><span class="p">,</span><span class="n">value</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">hook</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;---&gt; Select a device: &quot;</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">idProd</span><span class="p">,</span><span class="bp">self</span><span class="o">.</span><span class="n">idVen</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">devices</span><span class="p">[</span><span class="nb">int</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">hook</span><span class="p">)]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39;:&#39;</span><span class="p">)[</span><span class="mi">1</span><span class="p">:]</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">device</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">idVendor</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">idVen</span><span class="p">),</span><span class="n">idProduct</span><span class="o">=</span><span class="nb">int</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">idProd</span><span class="p">))</span>
    <span class="k">print</span><span class="p">(</span><span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">))</span>
    <span class="n">detachKernel</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;do you want to detach the device from it&#39;s kernel driver: [y/n] &quot;</span><span class="p">))</span>
    <span class="k">if</span> <span class="n">detachKernel</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="sd">&quot;&quot;&quot;https://stackoverflow.com/questions/23203563/pyusb-device-claimed-detach-kernel-driver-return-entity-not-found&quot;&quot;&quot;</span>
            <span class="n">confer</span> <span class="o">=</span> <span class="mi">1</span>
            <span class="k">for</span> <span class="n">configurations</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Disabling Interfaces on configuration: </span><span class="si">%d</span><span class="s2">&quot;</span> <span class="o">%</span><span class="n">confer</span><span class="p">)</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Disabling interfaces :</span><span class="se">\n\t</span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span><span class="n">configurations</span><span class="o">.</span><span class="n">bNumInterfaces</span><span class="p">)</span>
                <span class="k">for</span> <span class="n">inter</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="n">configurations</span><span class="o">.</span><span class="n">bNumInterfaces</span><span class="o">+</span><span class="mi">1</span><span class="p">):</span>
                    <span class="k">try</span><span class="p">:</span>
                        <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">is_kernel_driver_active</span><span class="p">(</span><span class="n">inter</span><span class="p">):</span>
                            <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">detach_kernel_driver</span><span class="p">(</span><span class="n">inter</span><span class="p">)</span>
                            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Disabled interface: </span><span class="si">%d</span><span class="s2">&quot;</span> <span class="o">%</span><span class="n">inter</span><span class="p">)</span>
                    <span class="k">except</span><span class="p">:</span>
                        <span class="k">pass</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Kernel driver detached&quot;</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">set_configuration</span><span class="p">()</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Failed to detach the kernel driver from the interfaces.&quot;</span><span class="p">,</span><span class="n">e</span> <span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">deviceInterfaces</span><span class="p">()</span>
        <span class="k">if</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Do you want to reset the device? [y/n]: &quot;</span><span class="p">)</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">reset</span><span class="p">()</span>
        <span class="k">try</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">precfg</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Configuration would you like to use: &quot;</span><span class="p">))</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">get_active_configuration</span><span class="p">()</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Interface would you like to use: &quot;</span><span class="p">))</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Alternate setting would you like to use: &quot;</span><span class="p">))</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">epin</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint IN would you like to use: &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">epout</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;which Endpoint OUT would you like to use: &quot;</span><span class="p">),</span> <span class="mi">16</span><span class="p">)</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="p">[(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfacenumber</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">Alternate</span><span class="p">)]</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">killthread</span> <span class="o">=</span> <span class="mi">0</span>
        <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
            <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>
            <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Couldn&#39;t get device configuration!&quot;</span><span class="p">)</span>
        <span class="n">claim</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Do you want pyUSB to claim the device interface: [y/n] &quot;</span><span class="p">))</span>
        <span class="k">if</span> <span class="n">claim</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
                <span class="n">usb</span><span class="o">.</span><span class="n">util</span><span class="o">.</span><span class="n">claim_interface</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">)</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Checking HID report retrieval</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
                <span class="k">print</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span><span class="p">)</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span> <span class="o">=</span> <span class="p">[]</span>
                    <span class="sd">&quot;&quot;&quot;Thanks https://wuffs.org/blog/mouse-adventures-part-5&quot;&quot;&quot;</span>
                    <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="nb">range</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="bp">self</span><span class="o">.</span><span class="n">leninterfaces</span><span class="o">+</span><span class="mi">1</span><span class="p">):</span>
                        <span class="k">try</span><span class="p">:</span>
                            <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="o">.</span><span class="n">append</span><span class="p">(</span><span class="n">binascii</span><span class="o">.</span><span class="n">hexlify</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">ctrl_transfer</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epin</span><span class="p">,</span><span class="mi">6</span><span class="p">,</span><span class="mh">0x2200</span><span class="p">,</span><span class="n">i</span><span class="p">,</span><span class="mh">0x400</span><span class="p">)))</span>
                            <span class="k">print</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">)</span>
                        <span class="k">except</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">USBError</span><span class="p">:</span>
                            <span class="k">pass</span>
                    <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">:</span>
                        <span class="k">print</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">)</span>
                    <span class="k">else</span><span class="p">:</span>
                        <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span> <span class="o">=</span> <span class="p">[]</span>
                <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                    <span class="k">print</span> <span class="p">(</span><span class="n">e</span><span class="p">)</span>
                    <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span> <span class="o">=</span> <span class="p">[]</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Couldn&#39;t get a hid report but we have claimed the device.&quot;</span><span class="p">)</span>
    <span class="k">if</span> <span class="nb">type</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span> <span class="ow">is</span> <span class="nb">type</span><span class="p">(</span><span class="bp">None</span><span class="p">):</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span> <span class="o">=</span> <span class="s2">&quot;UnkManufacturer&quot;</span>
    <span class="k">else</span><span class="p">:</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">manufacturer</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span> <span class="o">+</span> <span class="s2">&quot;-&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;-&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span> <span class="o">+</span> <span class="s2">&quot;-&quot;</span> <span class="o">+</span> <span class="nb">str</span><span class="p">(</span><span class="n">time</span><span class="p">())</span>
    <span class="n">cloneit</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Do you want to save this device&#39;s information?[y/n]&quot;</span><span class="p">)</span>
    <span class="k">if</span> <span class="n">cloneit</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">clonedev</span><span class="p">()</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.monInterfaceChng">
    <p>def <span class="ident">monInterfaceChng</span>(</p><p>self, ven, prod)</p>
    </div>
    

    
  
    <div class="desc"><p>thread in charge of monitoring interfaces for changes
:param ven: receives the vendorID of the device
:param prod: receives the productID of the device
:return: None</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.monInterfaceChng', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.monInterfaceChng" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">monInterfaceChng</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">ven</span><span class="p">,</span><span class="n">prod</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;thread in charge of monitoring interfaces for changes</span>
<span class="sd">    :param ven: receives the vendorID of the device</span>
<span class="sd">    :param prod: receives the productID of the device</span>
<span class="sd">    :return: None</span>
<span class="sd">    &quot;&quot;&quot;</span>
    <span class="n">temp</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">)</span>
    <span class="k">while</span> <span class="bp">True</span><span class="p">:</span>
            <span class="k">try</span><span class="p">:</span>
                <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">monIntKill</span> <span class="o">==</span> <span class="mi">1</span><span class="p">:</span>
                    <span class="k">break</span>
                <span class="n">device</span> <span class="o">=</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">find</span><span class="p">(</span><span class="n">idVendor</span><span class="o">=</span><span class="n">ven</span><span class="p">,</span> <span class="n">idProduct</span><span class="o">=</span><span class="n">prod</span><span class="p">)</span>
                <span class="k">if</span> <span class="n">temp</span> <span class="o">!=</span> <span class="nb">str</span><span class="p">(</span><span class="n">device</span><span class="p">):</span>
                    <span class="n">temp</span> <span class="o">=</span> <span class="nb">str</span><span class="p">(</span><span class="n">device</span><span class="p">)</span>
                    <span class="n">stdout</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;</span><span class="se">\n</span><span class="s2">Device Interfaces have changed!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
                    <span class="n">stdout</span><span class="o">.</span><span class="n">flush</span><span class="p">()</span>
                <span class="n">sleep</span><span class="p">(</span><span class="mi">10</span><span class="p">)</span>
            <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.releasedev">
    <p>def <span class="ident">releasedev</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>releases the device and re-attaches the kernel driver</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.releasedev', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.releasedev" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">releasedev</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;releases the device and re-attaches the kernel driver&quot;&quot;&quot;</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Releasing the Interface&quot;</span><span class="p">)</span>
    <span class="n">usb</span><span class="o">.</span><span class="n">util</span><span class="o">.</span><span class="n">release_interface</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">)</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Attaching the kernel driver&quot;</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">attach_kernel_driver</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">interfaces</span><span class="o">.</span><span class="n">bInterfaceNumber</span><span class="p">)</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Device released!&quot;</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.replaymsgs">
    <p>def <span class="ident">replaymsgs</span>(</p><p>self, direction=None, sequence=None, message=None)</p>
    </div>
    

    
  
    <div class="desc"><p>This method searches the USBLyzer parsed database and give you the option replay a message or all messages from host to device
:param direction: in or out
:param sequence: the sequence number you would like to select to reply
:param message: will allow you to send your selected message</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.replaymsgs', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.replaymsgs" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">replaymsgs</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">direction</span><span class="o">=</span><span class="bp">None</span><span class="p">,</span> <span class="n">sequence</span><span class="o">=</span><span class="bp">None</span> <span class="p">,</span> <span class="n">message</span><span class="o">=</span><span class="bp">None</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;This method searches the USBLyzer parsed database and give you the option replay a message or all messages from host to device</span>
<span class="sd">    :param direction: in or out</span>
<span class="sd">    :param sequence: the sequence number you would like to select to reply</span>
<span class="sd">    :param message: will allow you to send your selected message</span>
<span class="sd">    &quot;&quot;&quot;</span>
    <span class="n">count</span> <span class="o">=</span> <span class="mi">0</span>
    <span class="k">try</span><span class="p">:</span>
        <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="p">:</span>
            <span class="k">if</span> <span class="n">sequence</span> <span class="ow">is</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">direction</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">message</span> <span class="ow">is</span> <span class="bp">None</span><span class="p">:</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="s1">&#39;select RawBinary from &quot;</span><span class="si">%s</span><span class="s1">&quot; where io=&quot;</span><span class="si">%s</span><span class="s1">&quot;&#39;</span><span class="o">%</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">,</span><span class="n">direction</span><span class="p">))</span><span class="o">.</span><span class="n">fetchall</span><span class="p">()</span>
                <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span><span class="p">:</span>
                            <span class="n">count</span> <span class="o">+=</span> <span class="mi">1</span>
                            <span class="k">try</span><span class="p">:</span>
                                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">] ++++++++++v TO DEVICE v+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epout</span><span class="p">,</span> <span class="n">i</span><span class="p">[</span><span class="mi">0</span><span class="p">],</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">)</span>
                                <span class="k">print</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="mi">0</span><span class="p">])</span>
                                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">]++++++++++^ TO DEVICE ^+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                                <span class="n">sleep</span><span class="p">(</span><span class="mf">0.5</span><span class="p">)</span>
                            <span class="k">except</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">USBError</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">] ++++++++++v TO DEVICE v+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
                                <span class="k">print</span><span class="p">(</span><span class="n">e</span><span class="p">)</span>
                                <span class="k">if</span> <span class="n">e</span><span class="o">.</span><span class="n">args</span> <span class="o">==</span> <span class="p">(</span><span class="s1">&#39;Operation timed out&#39;</span><span class="p">,):</span>
                                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;timedout</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
                                    <span class="k">continue</span>
                                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[</span><span class="si">%d</span><span class="s2">]++++++++++^ TO DEVICE ^+++++++++++++&quot;</span><span class="o">%</span><span class="n">count</span><span class="p">)</span>
            <span class="k">elif</span> <span class="n">sequence</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">direction</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span> <span class="ow">and</span> <span class="n">message</span> <span class="ow">is</span> <span class="bp">None</span><span class="p">:</span>
                <span class="n">count</span> <span class="o">+=</span> <span class="mi">1</span>
                <span class="c1">#Not implemented yet</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="s1">&#39;select RawBinary from &quot;</span><span class="si">%s</span><span class="s1">&quot; where io=&quot;</span><span class="si">%s</span><span class="s1">&quot; and seq=</span><span class="si">%d</span><span class="s1">&#39;</span> <span class="o">%</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">,</span> <span class="n">direction</span><span class="p">,</span><span class="n">sequence</span><span class="p">))</span><span class="o">.</span><span class="n">fetchall</span><span class="p">()</span>
                <span class="n">pprint</span><span class="o">.</span><span class="n">pprint</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span><span class="p">[</span><span class="mi">0</span><span class="p">][</span><span class="mi">0</span><span class="p">])</span>
            <span class="k">elif</span> <span class="n">message</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span><span class="p">:</span>
                <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Sending your custom message.&quot;</span><span class="p">)</span>
                <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">epout</span><span class="p">,</span> <span class="n">message</span><span class="p">)</span>
    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;[-] Can&#39;t find messages with your search</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.searchmsgs">
    <p>def <span class="ident">searchmsgs</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>This method allows you to search and select all messages for a pattern</p>
<p>this method does not return anything</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.searchmsgs', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.searchmsgs" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">searchmsgs</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;</span>
<span class="sd">    This method allows you to search and select all messages for a pattern</span>
<span class="sd">    this method does not return anything</span>
<span class="sd">    &quot;&quot;&quot;</span>
    <span class="n">_cols</span> <span class="o">=</span> <span class="n">inspect</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbObj</span><span class="p">)</span>
    <span class="n">_coldict</span> <span class="o">=</span> <span class="p">{}</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">_names</span><span class="o">=</span> <span class="n">_cols</span><span class="o">.</span><span class="n">get_columns</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">)</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;id-&gt;Column&quot;</span><span class="p">)</span>
    <span class="k">for</span> <span class="n">i</span><span class="p">,</span><span class="n">j</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">_names</span><span class="p">):</span>
        <span class="n">_coldict</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">j</span><span class="p">[</span><span class="s1">&#39;name&#39;</span><span class="p">]</span>
    <span class="n">pprint</span><span class="o">.</span><span class="n">pprint</span><span class="p">(</span><span class="n">_coldict</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">colSelection</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Search in which column id: &quot;</span><span class="p">))</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">searcher</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Enter search text: &quot;</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="s1">&#39;select * from &quot;</span><span class="si">%s</span><span class="s1">&quot; where </span><span class="si">%s</span><span class="s1"> like &quot;</span><span class="si">%%%s%%</span><span class="s1">&quot;&#39;</span>\
                                                 <span class="o">%</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">,</span> <span class="n">_coldict</span><span class="p">[</span><span class="bp">self</span><span class="o">.</span><span class="n">colSelection</span><span class="p">],</span> <span class="bp">self</span><span class="o">.</span><span class="n">searcher</span><span class="p">))</span><span class="o">.</span><span class="n">fetchall</span><span class="p">()</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span> <span class="o">=</span> <span class="p">{}</span>
    <span class="k">for</span> <span class="n">i</span><span class="p">,</span><span class="n">j</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">searchResults</span><span class="p">):</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span><span class="p">[</span><span class="n">i</span><span class="p">]</span> <span class="o">=</span> <span class="n">j</span>
    <span class="n">pprint</span><span class="o">.</span><span class="n">pprint</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">msgSelected</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">searchdict</span><span class="p">[</span><span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Which message id to select: &quot;</span><span class="p">))]</span>
    <span class="k">print</span> <span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">msgSelected</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.setupGadgetFS">
    <p>def <span class="ident">setupGadgetFS</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>setup variables for gadgetFS : Linux Only, on Raspberry Pi Zero best option
This method does not require any parameters.
calling this method creates a bash script file inside the directory ./gadgetscripts/ which can then be pushed
and executed on the pi Zero to emulate the device being tested.</p>
<p>This method returns nothing.</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.setupGadgetFS', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.setupGadgetFS" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">setupGadgetFS</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot; setup variables for gadgetFS : Linux Only, on Raspberry Pi Zero best option</span>
<span class="sd">    This method does not require any parameters.</span>
<span class="sd">    calling this method creates a bash script file inside the directory ./gadgetscripts/ which can then be pushed</span>
<span class="sd">    and executed on the pi Zero to emulate the device being tested.</span>
<span class="sd">    This method returns nothing.</span>
<span class="sd">    &quot;&quot;&quot;</span>
    <span class="k">try</span><span class="p">:</span>
        <span class="n">agfsscr</span> <span class="o">=</span> <span class="nb">open</span><span class="p">(</span><span class="s2">&quot;gadgetscripts/&quot;</span><span class="o">+</span><span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span><span class="o">+</span><span class="s2">&quot;.sh&quot;</span><span class="p">,</span><span class="s1">&#39;w&#39;</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;setting up: &quot;</span><span class="o">+</span><span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Aquiring info about the device for Gadetfs</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">idVen</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">)</span>
        <span class="n">idProd</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">)</span>
        <span class="n">manufacturer</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">manufacturer</span>
        <span class="n">bcdDev</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdDevice</span><span class="p">)</span>
        <span class="n">bcdUSB</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bcdUSB</span><span class="p">)</span>
        <span class="n">serial</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">serial_number</span>
        <span class="sd">&quot;&quot;&quot;http://irq5.io/2016/12/22/raspberry-pi-zero-as-multiple-usb-gadgets/&quot;&quot;&quot;</span>
        <span class="n">windows</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;are you going to configure this gadget to work with windows [y/n] ?&quot;</span><span class="p">)</span><span class="o">.</span><span class="n">lower</span><span class="p">()</span>
        <span class="k">if</span> <span class="n">windows</span> <span class="o">==</span> <span class="s1">&#39;y&#39;</span><span class="p">:</span>
            <span class="n">bDevClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="mh">0xEF</span><span class="p">)</span>
            <span class="n">bDevSubClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="mh">0x02</span><span class="p">)</span>
            <span class="n">protocol</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="mh">0x01</span><span class="p">)</span>
        <span class="k">else</span><span class="p">:</span>
            <span class="n">bDevClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceClass</span><span class="p">)</span>
            <span class="n">bDevSubClass</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceSubClass</span><span class="p">)</span>
            <span class="n">protocol</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bDeviceProtocol</span><span class="p">)</span>
        <span class="n">MaxPacketSize</span> <span class="o">=</span> <span class="s1">&#39;0x{:04X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">)</span>
        <span class="k">if</span> <span class="nb">len</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">)</span> <span class="o">!=</span> <span class="mi">0</span><span class="p">:</span>
            <span class="k">for</span> <span class="n">i</span><span class="p">,</span><span class="n">j</span> <span class="ow">in</span> <span class="nb">enumerate</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">):</span>
                <span class="k">print</span><span class="p">(</span><span class="n">i</span><span class="p">,</span><span class="s2">&quot;] &quot;</span><span class="p">,</span><span class="n">j</span><span class="p">)</span>
            <span class="n">hidq</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Which report would you like to use? &quot;</span><span class="p">))</span>
            <span class="n">hidreport</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device_hidrep</span><span class="p">[</span><span class="n">hidq</span><span class="p">]</span>
        <span class="k">else</span><span class="p">:</span>
            <span class="n">hidreport</span><span class="o">=</span><span class="s1">&#39;&#39;</span><span class="o">.</span><span class="n">encode</span><span class="p">(</span><span class="s1">&#39;utf-8&#39;</span><span class="p">)</span>
        <span class="n">bmAttributes</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bmAttributes</span><span class="p">)</span>
        <span class="n">MaxPower</span> <span class="o">=</span> <span class="s1">&#39;0x{:02X}&#39;</span><span class="o">.</span><span class="n">format</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">devcfg</span><span class="o">.</span><span class="n">bMaxPower</span><span class="p">)</span>
        <span class="n">product</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">product</span>
        <span class="n">basedir</span> <span class="o">=</span> <span class="s2">&quot;/sys/kernel/config/usb_gadget&quot;</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;- Creating Bash script!</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;#!/bin/bash</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;rmmod g_serial</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;modprobe libcomposite</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;cd /sys/kernel/config/usb_gadget/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir g &amp;&amp; cd g</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir -p /sys/kernel/config/usb_gadget/g/strings/0x409/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir -p /sys/kernel/config/usb_gadget/g/functions/hid.usb0/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;mkdir -p /sys/kernel/config/usb_gadget/g/configs/c.1/strings/0x409/</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/idVendor</span><span class="se">\n</span><span class="s2">&quot;</span><span class="o">%</span><span class="p">(</span><span class="n">idVen</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/idProduct</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">idProd</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bcdDevice</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bcdDev</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bcdUSB</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bcdUSB</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bDeviceClass</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bDevClass</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bDeviceSubClass</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bDevSubClass</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bDeviceProtocol</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">protocol</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/bMaxPacketSize0</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">MaxPacketSize</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/strings/0x409/serialnumber</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">serial</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/strings/0x409/manufacturer</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">manufacturer</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/strings/0x409/product</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">product</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/configs/c.1/MaxPower</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">MaxPower</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/configs/c.1/bmAttributes</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bmAttributes</span><span class="p">,</span> <span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;Default Configuration&#39; &gt; </span><span class="si">%s</span><span class="s2">/g/configs/c.1/strings/0x409/configuration</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span><span class="p">(</span><span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/protocol</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span><span class="p">(</span><span class="n">protocol</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/report_length</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="nb">len</span><span class="p">(</span><span class="n">hidreport</span><span class="p">),</span><span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo </span><span class="si">%s</span><span class="s2"> &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/subclass</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">bDevSubClass</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;echo &#39;</span><span class="si">%s</span><span class="s2">&#39; | xxd -r -ps &gt; </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0/report_desc</span><span class="se">\n</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="p">(</span><span class="n">hidreport</span><span class="o">.</span><span class="n">decode</span><span class="p">(</span><span class="s2">&quot;utf-8&quot;</span><span class="p">)</span> <span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;ln -s </span><span class="si">%s</span><span class="s2">/g/functions/hid.usb0 </span><span class="si">%s</span><span class="s2">/g/configs/c.1</span><span class="se">\n</span><span class="s2">&quot;</span><span class="o">%</span><span class="p">(</span><span class="n">basedir</span><span class="p">,</span><span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;udevadm settle -t 5 || :</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;ls /sys/class/udc/ &gt; </span><span class="si">%s</span><span class="s2">/g/UDC</span><span class="se">\n</span><span class="s2">&quot;</span><span class="o">%</span><span class="p">(</span><span class="n">basedir</span><span class="p">))</span>
        <span class="n">agfsscr</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;- Done wrote bash script. Try testing your gadget</span><span class="se">\n</span><span class="s2">&quot;</span><span class="p">)</span>
    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;You need to call FindSelect() then clonedev() method method prior to setting up GadgetFS&quot;</span><span class="p">,</span> <span class="n">e</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.sniffdevice">
    <p>def <span class="ident">sniffdevice</span>(</p><p>self, endpoint, pts, queue)</p>
    </div>
    

    
  
    <div class="desc"><p>read the communication between the device to hosts
:param endpoint: endpoint address you want to read from
:param pts: if you want to read the device without queues and send output to a specific tty
:param queue: is you will use the queues for a full proxy between target and host
:return: None</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.sniffdevice', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.sniffdevice" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">sniffdevice</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span> <span class="n">endpoint</span><span class="p">,</span> <span class="n">pts</span><span class="p">,</span> <span class="n">queue</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot; read the communication between the device to hosts</span>
<span class="sd">   :param endpoint: endpoint address you want to read from</span>
<span class="sd">   :param pts: if you want to read the device without queues and send output to a specific tty</span>
<span class="sd">   :param queue: is you will use the queues for a full proxy between target and host</span>
<span class="sd">   :return: None</span>
<span class="sd">    &quot;&quot;&quot;</span>
    <span class="k">with</span> <span class="nb">open</span><span class="p">(</span><span class="s1">&#39;</span><span class="si">%s</span><span class="s1">&#39;</span><span class="o">%</span><span class="p">(</span><span class="n">pts</span><span class="o">.</span><span class="n">strip</span><span class="p">()),</span> <span class="s1">&#39;w&#39;</span><span class="p">)</span> <span class="k">as</span> <span class="n">ptsx</span><span class="p">:</span>
        <span class="k">while</span> <span class="bp">True</span><span class="p">:</span>
            <span class="k">if</span> <span class="bp">self</span><span class="o">.</span><span class="n">killthread</span> <span class="o">==</span> <span class="mi">1</span><span class="p">:</span>
                <span class="n">ptsx</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;Thread Terminated Successfully&quot;</span><span class="p">)</span>
                <span class="k">break</span>
            <span class="k">try</span><span class="p">:</span>
                    <span class="n">ptsx</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="n">binascii</span><span class="o">.</span><span class="n">hexlify</span><span class="p">(</span><span class="nb">bytearray</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">read</span><span class="p">(</span><span class="n">endpoint</span><span class="p">,</span> <span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">bMaxPacketSize0</span><span class="p">)))</span><span class="o">.</span><span class="n">decode</span><span class="p">(</span><span class="s1">&#39;utf-8&#39;</span><span class="p">)</span><span class="o">+</span><span class="s2">&quot;</span><span class="se">\r\n</span><span class="s2">&quot;</span><span class="p">)</span>
                    <span class="n">ptsx</span><span class="o">.</span><span class="n">write</span><span class="p">(</span><span class="s2">&quot;-----------------^^^FROM DEVICE^^^----------------</span><span class="se">\r\n</span><span class="s2">&quot;</span><span class="p">)</span>
                    <span class="n">sleep</span><span class="p">(</span><span class="mf">0.5</span><span class="p">)</span>
            <span class="k">except</span> <span class="n">usb</span><span class="o">.</span><span class="n">core</span><span class="o">.</span><span class="n">USBError</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                <span class="k">if</span> <span class="n">e</span><span class="o">.</span><span class="n">args</span> <span class="o">==</span> <span class="p">(</span><span class="s1">&#39;Operation timed out</span><span class="se">\r\n</span><span class="s1">&#39;</span><span class="p">,):</span>
                    <span class="k">pass</span>
                <span class="k">pass</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.startMITMusbWifi">
    <p>def <span class="ident">startMITMusbWifi</span>(</p><p>self)</p>
    </div>
    

    
  
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.startMITMusbWifi', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.startMITMusbWifi" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">startMITMusbWifi</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">isQconnected</span> <span class="o">=</span> <span class="mi">0</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">startMITMProxyThread</span> <span class="o">=</span> <span class="n">threading</span><span class="o">.</span><span class="n">Thread</span><span class="p">(</span><span class="n">target</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">MITMproxy</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">startMITMProxyThread</span><span class="o">.</span><span class="n">start</span><span class="p">()</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.startMonInterfaceChng">
    <p>def <span class="ident">startMonInterfaceChng</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>This method Allows you to monitor a device ever 10 second incase it suddenly changes its configuration.
Like when switching and Android phone from MTP to PTP . you'll get a notification so you can check
your inferfaces and adapt to that change using changeintf() method</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.startMonInterfaceChng', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.startMonInterfaceChng" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">startMonInterfaceChng</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;This method Allows you to monitor a device ever 10 second incase it suddenly changes its configuration.</span>
<span class="sd">    Like when switching and Android phone from MTP to PTP . you&#39;ll get a notification so you can check</span>
<span class="sd">    your inferfaces and adapt to that change using changeintf() method</span>
<span class="sd">    &quot;&quot;&quot;</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Interface monitoring thread has started.&quot;</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">monIntKill</span> <span class="o">=</span> <span class="mi">0</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">monIntThread</span> <span class="o">=</span> <span class="n">threading</span><span class="o">.</span><span class="n">Thread</span><span class="p">(</span><span class="n">target</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">monInterfaceChng</span><span class="p">,</span><span class="n">args</span><span class="o">=</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idVendor</span><span class="p">,</span><span class="bp">self</span><span class="o">.</span><span class="n">device</span><span class="o">.</span><span class="n">idProduct</span><span class="p">,))</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">monIntThread</span><span class="o">.</span><span class="n">start</span><span class="p">()</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.startSniffReadThread">
    <p>def <span class="ident">startSniffReadThread</span>(</p><p>self, endpoint=None, pts=None, queue=None)</p>
    </div>
    

    
  
    <div class="desc"><p>This is a thread to continuously read the replies from the device and dependent on what you pass to the method either pts or queue
:param endpoint: endpoint address you want to read from
:param pts: if you want to read the device without queues and send output to a specific tty
:param queue: is you will use the queues for a full proxy between target and host
:return: None</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.startSniffReadThread', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.startSniffReadThread" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">startSniffReadThread</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">endpoint</span><span class="o">=</span><span class="bp">None</span><span class="p">,</span> <span class="n">pts</span><span class="o">=</span><span class="bp">None</span><span class="p">,</span> <span class="n">queue</span><span class="o">=</span><span class="bp">None</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot; This is a thread to continuously read the replies from the device and dependent on what you pass to the method either pts or queue</span>
<span class="sd">   :param endpoint: endpoint address you want to read from</span>
<span class="sd">   :param pts: if you want to read the device without queues and send output to a specific tty</span>
<span class="sd">   :param queue: is you will use the queues for a full proxy between target and host</span>
<span class="sd">   :return: None</span>
<span class="sd">   &quot;&quot;&quot;</span>
    <span class="k">if</span> <span class="n">pts</span> <span class="ow">is</span> <span class="ow">not</span> <span class="bp">None</span><span class="p">:</span>
        <span class="n">mypts</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Open a new terminal and type &#39;tty&#39; and input the pts number: (/dev/pts/X) &quot;</span><span class="p">)</span>
        <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Press Enter when ready..on </span><span class="si">%s</span><span class="s2">&quot;</span> <span class="o">%</span> <span class="n">mypts</span><span class="p">)</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">readerThread</span> <span class="o">=</span> <span class="n">threading</span><span class="o">.</span><span class="n">Thread</span><span class="p">(</span><span class="n">target</span><span class="o">=</span><span class="bp">self</span><span class="o">.</span><span class="n">sniffdevice</span><span class="p">,</span> <span class="n">args</span><span class="o">=</span><span class="p">(</span><span class="n">endpoint</span><span class="p">,</span> <span class="n">pts</span><span class="p">,</span> <span class="n">queue</span><span class="p">,))</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">readerThread</span><span class="o">.</span><span class="n">start</span><span class="p">()</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.stopMITMusbWifi">
    <p>def <span class="ident">stopMITMusbWifi</span>(</p><p>self)</p>
    </div>
    

    
  
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.stopMITMusbWifi', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.stopMITMusbWifi" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">stopMITMusbWifi</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">isQconnected</span> <span class="o">=</span> <span class="mi">1</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">qconnect2</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">qconnect</span><span class="o">.</span><span class="n">close</span><span class="p">()</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">startMITMProxyThread</span><span class="o">.</span><span class="n">join</span><span class="p">()</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;MITM Proxy has now been terminated!&quot;</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.stopMonInterfaceChang">
    <p>def <span class="ident">stopMonInterfaceChang</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>Stops the interface monitor thread</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.stopMonInterfaceChang', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.stopMonInterfaceChang" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">stopMonInterfaceChang</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;Stops the interface monitor thread&quot;&quot;&quot;</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">monIntKill</span> <span class="o">=</span> <span class="mi">1</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">monIntThread</span><span class="o">.</span><span class="n">join</span><span class="p">()</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Monitoring of interface changes has stopped&quot;</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.stopSniffing">
    <p>def <span class="ident">stopSniffing</span>(</p><p>self)</p>
    </div>
    

    
  
    <div class="desc"><p>Kills the sniffing thread</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.stopSniffing', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.stopSniffing" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">stopSniffing</span><span class="p">(</span><span class="bp">self</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;Kills the sniffing thread&quot;&quot;&quot;</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">killthread</span> <span class="o">=</span> <span class="mi">1</span>
    <span class="bp">self</span><span class="o">.</span><span class="n">readerThread</span><span class="o">.</span><span class="n">join</span><span class="p">()</span>
    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Sniffing has stopped successfully!&quot;</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
            
  <div class="item">
    <div class="name def" id="libagfs.agfs.usblyzerparse">
    <p>def <span class="ident">usblyzerparse</span>(</p><p>self, dbname)</p>
    </div>
    

    
  
    <div class="desc"><p>This method will parse your xml exported from usblyzer and then import them into a database</p>
<p>:param dbname: this parameter is used to create a sqlite database in the folder ./databases with the specified name passed.</p>
<p>this method returns nothing</p></div>
  <div class="source_cont">
  <p class="source_link"><a href="javascript:void(0);" onclick="toggle('source-libagfs.agfs.usblyzerparse', this);">Show source &equiv;</a></p>
  <div id="source-libagfs.agfs.usblyzerparse" class="source">
    <div class="codehilite"><pre><span></span><span class="k">def</span> <span class="nf">usblyzerparse</span><span class="p">(</span><span class="bp">self</span><span class="p">,</span><span class="n">dbname</span><span class="p">):</span>
    <span class="sd">&quot;&quot;&quot;This method will parse your xml exported from usblyzer and then import them into a database</span>
<span class="sd">    :param dbname: this parameter is used to create a sqlite database in the folder ./databases with the specified name passed.</span>
<span class="sd">    this method returns nothing</span>
<span class="sd">    &quot;&quot;&quot;</span>
    <span class="k">try</span><span class="p">:</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">dbname</span> <span class="o">=</span> <span class="s2">&quot;databases/&quot;</span><span class="o">+</span><span class="n">dbname</span><span class="o">+</span><span class="s2">&quot;_&quot;</span><span class="o">+</span><span class="bp">self</span><span class="o">.</span><span class="n">SelectedDevice</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Creating Tables&quot;</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">dbObj</span><span class="p">,</span><span class="n">_table</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">createdb</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">dbname</span><span class="p">)</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">connection</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">dbObj</span><span class="o">.</span><span class="n">connect</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">transaction</span> <span class="o">=</span> <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">begin</span><span class="p">()</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">xmlfile</span> <span class="o">=</span> <span class="nb">input</span><span class="p">(</span><span class="s2">&quot;Enter  Path to USBlyzer xml dump: &quot;</span><span class="p">)</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Parsing the file..&quot;</span><span class="p">)</span>
        <span class="k">with</span> <span class="nb">open</span><span class="p">(</span><span class="bp">self</span><span class="o">.</span><span class="n">xmlfile</span><span class="p">)</span> <span class="k">as</span> <span class="n">fd</span><span class="p">:</span>
            <span class="bp">self</span><span class="o">.</span><span class="n">xmlobj</span> <span class="o">=</span> <span class="n">xmltodict</span><span class="o">.</span><span class="n">parse</span><span class="p">(</span><span class="n">fd</span><span class="o">.</span><span class="n">read</span><span class="p">())</span>
        <span class="k">print</span> <span class="p">(</span><span class="s2">&quot;Inserting into database..&quot;</span><span class="p">)</span>
        <span class="k">for</span> <span class="n">i</span> <span class="ow">in</span> <span class="bp">self</span><span class="o">.</span><span class="n">xmlobj</span><span class="p">[</span><span class="s1">&#39;USBlyzerXmlReport&#39;</span><span class="p">][</span><span class="s1">&#39;Items&#39;</span><span class="p">][</span><span class="s1">&#39;Item&#39;</span><span class="p">]:</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="n">_type</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;Type&#39;</span><span class="p">]</span>
                <span class="k">except</span><span class="p">:</span>
                    <span class="n">_type</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="n">_duration</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;Duration&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s1">&#39; &#39;</span><span class="p">)[</span><span class="mi">0</span><span class="p">]</span>
                <span class="k">except</span><span class="p">:</span>
                    <span class="n">_duration</span> <span class="o">=</span> <span class="s1">&#39;0.0&#39;</span>
                <span class="k">if</span> <span class="s2">&quot;-&quot;</span> <span class="ow">in</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;Seq&#39;</span><span class="p">]:</span>
                    <span class="n">_seq</span><span class="p">,</span> <span class="n">_replyfrom</span>  <span class="o">=</span> <span class="nb">map</span><span class="p">(</span><span class="nb">int</span><span class="p">,</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;Seq&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">split</span><span class="p">(</span><span class="s2">&quot;-&quot;</span><span class="p">))</span>
                <span class="k">else</span><span class="p">:</span>
                    <span class="n">_seq</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;Seq&#39;</span><span class="p">])</span> <span class="c1">#seq</span>
                    <span class="n">_replyfrom</span> <span class="o">=</span> <span class="mi">0</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="n">_io</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;IO&#39;</span><span class="p">]</span> <span class="c1">#IO</span>
                <span class="k">except</span><span class="p">:</span>
                    <span class="n">_io</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="n">_cie</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;CIE&#39;</span><span class="p">]</span> <span class="c1">#CIE</span>
                <span class="k">except</span><span class="p">:</span>
                    <span class="n">_cie</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="n">_devObj</span> <span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;DevObjAddr&#39;</span><span class="p">]</span> <span class="c1">#devobjaddr</span>
                <span class="k">except</span><span class="p">:</span>
                    <span class="n">_devObj</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="n">_irpAddr</span><span class="o">=</span> <span class="n">i</span><span class="p">[</span><span class="s1">&#39;IrpAddr&#39;</span><span class="p">]</span>  <span class="c1"># irpaddr</span>
                <span class="k">except</span><span class="p">:</span>
                    <span class="n">_irpAddr</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                <span class="k">try</span><span class="p">:</span>
                    <span class="n">_mSize</span> <span class="o">=</span> <span class="nb">int</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;RawDataSize&#39;</span><span class="p">])</span> <span class="c1"># raw size</span>
                <span class="k">except</span><span class="p">:</span>
                    <span class="n">_mSize</span> <span class="o">=</span> <span class="mi">0</span>
                <span class="k">try</span><span class="p">:</span>
                   <span class="n">_mData</span> <span class="o">=</span> <span class="s1">&#39;&#39;</span><span class="o">.</span><span class="n">join</span><span class="p">(</span><span class="n">i</span><span class="p">[</span><span class="s1">&#39;RawData&#39;</span><span class="p">]</span><span class="o">.</span><span class="n">split</span><span class="p">())</span>
                   <span class="n">_mDataAscii</span> <span class="o">=</span> <span class="n">binascii</span><span class="o">.</span><span class="n">unhexlify</span><span class="p">(</span><span class="n">_mData</span><span class="p">)</span>
                <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                    <span class="n">_mData</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                    <span class="n">_mDataAscii</span> <span class="o">=</span> <span class="s2">&quot;&quot;</span>
                <span class="k">try</span><span class="p">:</span>
                        <span class="n">_insert</span> <span class="o">=</span> <span class="n">_table</span><span class="o">.</span><span class="n">insert</span><span class="p">()</span><span class="o">.</span><span class="n">values</span><span class="p">(</span>
                            <span class="n">Type</span> <span class="o">=</span> <span class="n">_type</span><span class="p">,</span>
                            <span class="n">seq</span><span class="o">=</span><span class="n">_seq</span><span class="p">,</span>
                            <span class="n">io</span><span class="o">=</span><span class="n">_io</span><span class="p">,</span>
                            <span class="n">cie</span><span class="o">=</span><span class="n">_cie</span><span class="p">,</span>
                            <span class="n">Duration</span><span class="o">=</span><span class="n">_duration</span><span class="p">,</span>
                            <span class="n">DevObjAddr</span> <span class="o">=</span><span class="n">_devObj</span><span class="p">,</span>
                            <span class="n">irpaddr</span><span class="o">=</span><span class="n">_irpAddr</span><span class="p">,</span>
                            <span class="n">RawDataSize</span> <span class="o">=</span> <span class="n">_mSize</span><span class="p">,</span>
                            <span class="n">RawData</span> <span class="o">=</span><span class="n">_mData</span><span class="p">,</span>
                            <span class="n">RawBinary</span> <span class="o">=</span> <span class="n">_mDataAscii</span><span class="p">,</span>
                            <span class="n">replyfrom</span> <span class="o">=</span><span class="n">_replyfrom</span><span class="p">)</span>
                        <span class="bp">self</span><span class="o">.</span><span class="n">connection</span><span class="o">.</span><span class="n">execute</span><span class="p">(</span><span class="n">_insert</span><span class="p">)</span>
                <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
                    <span class="k">print</span><span class="p">(</span><span class="s2">&quot;unable to insert data into database!&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>
                    <span class="k">break</span>
        <span class="bp">self</span><span class="o">.</span><span class="n">transaction</span><span class="o">.</span><span class="n">commit</span><span class="p">()</span>
    <span class="k">except</span> <span class="ne">Exception</span> <span class="k">as</span> <span class="n">e</span><span class="p">:</span>
        <span class="k">print</span><span class="p">(</span><span class="s2">&quot;Unable to create or parse!&quot;</span><span class="p">,</span><span class="n">e</span><span class="p">)</span>
</pre></div>

  </div>
</div>

  </div>
  
      </div>
      </div>

  </section>

    </article>
  <div class="clear"> </div>
  <footer id="footer">
    <p>
      Documentation generated by
      <a href="https://github.com/BurntSushi/pdoc">pdoc 0.3.2</a>
    </p>

    <p>pdoc is in the public domain with the
      <a href="http://unlicense.org">UNLICENSE</a></p>

    <p>Design by <a href="http://nadh.in">Kailash Nadh</a></p>
  </footer>
</div>
</body>
</html>
