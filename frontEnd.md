/* CSS Document */

.header{width:1200px; max-height:80px; background:red; float:left;}
.headerLogo{width:400px; min-height:20px; float:left;}
.headerForm{width: 400px; min-height:20px; float:left;}
.headerSocial{width:400px; min-height:20px; float:left;}

.content{width:1200px; min-height:20px; background:yellow; float:left;}
.footer{width:1200px; min-height:20px; background:green; float:left;}



/* Extra small devices (portrait phones, less than 576px)*/
@media (max-width: 575.98px) {
.header{width:556px;}
.headerLogo,.headerForm,.headerSocial{width:184px;}
.content{width:556px;}
.footer{width:556px;}
}

/* Small devices (landscape phones, 576px and up)*/
@media (min-width: 576px) and (max-width: 767.98px) { 
.header{width:748px;}
.headerLogo,.headerForm,.headerSocial{width:249px;}
.content{width:748px;}
.footer{width:748px;}
}

/* Medium devices (tablets, 768px and up)*/
@media (min-width: 768px) and (max-width: 991.98px) { 
.header{width:972px;}
.headerLogo,.headerForm,.headerSocial{width:324px;}
.content{width:972px;}
.footer{width:972px;}
}

/* Large devices (desktops, 992px and up)*/
@media (min-width: 992px) and (max-width: 1199.98px) {
.header{width:1180px;}
.headerLogo,.headerForm,.headerSocial{width:392px;}
.content{width:1180px;}
.footer{width:1180px;}
}

/* Extra large devices (large desktops, 1200px and up)*/
@media (min-width: 1200px) {
.header, .content, .footer{margin: auto;}

}

