# spotify-yt-player
Spotify-inspired music web app with YouTube playback and playlist imports
<!DOCTYPE html><html lang="en-US" itemscope itemtype="http://schema.org/WebPage"><head><script nonce="t5QT6j54aipWTe2EOTmKFA">window['ppConfig'] = {productName: '6b8ce7c01e3dacd3d2c7a8cd322ff979', deleteIsEnforced:  false , sealIsEnforced:  false , heartbeatRate:  0.5 , periodicReportingRateMillis:  60000.0 , disableAllReporting:  false };(function(){'use strict';function k(a){var b=0;return function(){return b<a.length?{done:!1,value:a[b++]}:{done:!0}}}function l(a){var b=typeof Symbol!="undefined"&&Symbol.iterator&&a[Symbol.iterator];if(b)return b.call(a);if(typeof a.length=="number")return{next:k(a)};throw Error(String(a)+" is not an iterable or ArrayLike");}function m(a,b){var c;b&&!b.done&&(c=a["return"])&&c.call(a)}
var n=typeof Object.defineProperties=="function"?Object.defineProperty:function(a,b,c){if(a==Array.prototype||a==Object.prototype)return a;a[b]=c.value;return a};function p(a){a=["object"==typeof globalThis&&globalThis,a,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var b=0;b<a.length;++b){var c=a[b];if(c&&c.Math==Math)return c}throw Error("Cannot find global object");}var q=p(this);
function r(a,b){if(b)a:{var c=q;a=a.split(".");for(var d=0;d<a.length-1;d++){var e=a[d];if(!(e in c))break a;c=c[e]}a=a[a.length-1];d=c[a];b=b(d);b!=d&&b!=null&&n(c,a,{configurable:!0,writable:!0,value:b})}}r("Object.is",function(a){return a?a:function(b,c){return b===c?b!==0||1/b===1/c:b!==b&&c!==c}});
r("Array.prototype.includes",function(a){return a?a:function(b,c){var d=this;d instanceof String&&(d=String(d));var e=d.length;c=c||0;for(c<0&&(c=Math.max(c+e,0));c<e;c++){var f=d[c];if(f===b||Object.is(f,b))return!0}return!1}});
r("String.prototype.includes",function(a){return a?a:function(b,c){if(this==null)throw new TypeError("The 'this' value for String.prototype.includes must not be null or undefined");if(b instanceof RegExp)throw new TypeError("First argument to String.prototype.includes must not be a regular expression");return this.indexOf(b,c||0)!==-1}});function t(a,b,c){a("https://csp.withgoogle.com/csp/proto/"+encodeURIComponent(b),JSON.stringify(c))}function u(){var a;if((a=window.ppConfig)==null?0:a.disableAllReporting)return function(){};var b,c,d,e;return(e=(b=window)==null?void 0:(c=b.navigator)==null?void 0:(d=c.sendBeacon)==null?void 0:d.bind(navigator))!=null?e:v}function v(a,b){var c=new XMLHttpRequest;c.open("POST",a);c.send(b)}
function w(){var a=(x=Object.prototype)==null?void 0:x.__lookupGetter__("__proto__"),b=y,c=z;return function(){var d=a.call(this),e,f,g,h;t(c,b,{type:"ACCESS_GET",origin:(f=window.location.origin)!=null?f:"unknown",report:{className:(g=d==null?void 0:(e=d.constructor)==null?void 0:e.name)!=null?g:"unknown",stackTrace:(h=Error().stack)!=null?h:"unknown"}});return d}}
function A(){var a=(B=Object.prototype)==null?void 0:B.__lookupSetter__("__proto__"),b=y,c=z;return function(d){d=a.call(this,d);var e,f,g,h;t(c,b,{type:"ACCESS_SET",origin:(f=window.location.origin)!=null?f:"unknown",report:{className:(g=d==null?void 0:(e=d.constructor)==null?void 0:e.name)!=null?g:"unknown",stackTrace:(h=Error().stack)!=null?h:"unknown"}});return d}}function C(a,b){D(a.productName,b);setInterval(function(){D(a.productName,b)},a.periodicReportingRateMillis)}
var E="constructor __defineGetter__ __defineSetter__ hasOwnProperty __lookupGetter__ __lookupSetter__ isPrototypeOf propertyIsEnumerable toString valueOf __proto__ toLocaleString x_ngfn_x".split(" "),F=E.concat,G=navigator.userAgent.match(/Firefox\/([0-9]+)\./),H=(!G||G.length<2?0:Number(G[1])<75)?["toSource"]:[],I;if(H instanceof Array)I=H;else{for(var J=l(H),K,L=[];!(K=J.next()).done;)L.push(K.value);I=L}var M=F.call(E,I),N=[];
function D(a,b){var c=[],d=l(Object.getOwnPropertyNames(Object.prototype)),e=d.next();try{for(;!e.done;e=d.next()){var f=e.value;M.includes(f)||N.includes(f)||c.push(f)}}finally{m(d,e)}e=Object.prototype;d=[];for(f=0;f<c.length;f++){var g=c[f];d[f]={name:g,descriptor:Object.getOwnPropertyDescriptor(Object.prototype,g),type:typeof e[g]}}if(d.length!==0){c=l(d);e=c.next();try{for(;!e.done;e=c.next())N.push(e.value.name)}finally{m(c,e)}var h;t(b,a,{type:"SEAL",origin:(h=window.location.origin)!=null?
h:"unknown",report:{blockers:d}})}};var O=Math.random(),P=u(),Q=window.ppConfig;Q&&(Q.disableAllReporting||Q.deleteIsEnforced&&Q.sealIsEnforced||O<Q.heartbeatRate&&t(P,Q.productName,{origin:window.location.origin,type:"HEARTBEAT"}));var z=u(),R=window.ppConfig;if(R)if(R.deleteIsEnforced)delete Object.prototype.__proto__;else if(!R.disableAllReporting){var y=R.productName;try{var x,B;Object.defineProperty(Object.prototype,"__proto__",{enumerable:!1,get:w(),set:A()})}catch(a){}}
(function(){var a=u(),b=window.ppConfig;b&&(b.sealIsEnforced?Object.seal(Object.prototype):b.disableAllReporting||(document.readyState!=="loading"?C(b,a):document.addEventListener("DOMContentLoaded",function(){C(b,a)})))})();}).call(this);
</script><meta charset="utf-8"><script nonce="t5QT6j54aipWTe2EOTmKFA">var DOCS_timing={}; DOCS_timing['sl']=new Date().getTime();</script><script nonce="t5QT6j54aipWTe2EOTmKFA">function _DumpException(e) {throw e;}</script><script data-id="_gd" nonce="t5QT6j54aipWTe2EOTmKFA">window.WIZ_global_data = {"K1cgmc":"%.@.[null,null,null,[3,1,[1795199536,6516000],4,null,null,null,[1796113264,633913000]],null,25]]","gnD3ee":"%.@.null,null,null,\"https://drive.google.com/viewer/main\"]","nQyAE":{}};</script><script nonce="t5QT6j54aipWTe2EOTmKFA">_docs_flag_initialData={"docs-enpi2":true,"atari-esobi":false,"atari-emtpr":false,"atari-eibrm":false,"atari-eipim":false,"atari-etm":false,"atari-mfsnd":10,"docs-text-usc":true,"docs-text-elsmk":false,"docs-text-elsms":false,"atari-bae":false,"docs-text-etsrdpn":false,"docs-text-etsrds":false,"docs-text-endes":false,"docs-text-escpv":true,"docs-text-ecfs":false,"docs-text-eetxp":false,"docs-text-ettctvs":false,"docs-text-escoubs":false,"docs-text-escivs":false,"docs-text-escitrbs":false,"docs-text-epsi":false,"docs-text-esic":false,"docs-text-elss":false,"docs-text-ebrfs":false,"docs-text-etocs":false,"docs-text-eeds":false,"docs-text-esbefr":false,"docs-etshc":false,"docs-efsmsdl":false,"docs-text-eiosmc":false,"docs-text-ebrmkc":false,"docs-text-eccmkc":false,"docs-text-ehlb":false,"docs-text-dwit":false,"docs-eec":true,"docs-eecac":true,"docs-text-ebwpw":false,"docs-elsp":false,"docs-text-eoblor":false,"docs-esff":false,"docs-text-esprooc":false,"docs-ets":false,"docs-text-eurlsilu":false,"docs-idu":false,"docs-sup":"","docs-dli":false,"docs-liap":"/naLogImpressions","ilcm":{"eui":"AHKXmL151TW6nB8W08LOqdRjAz5UDON_hdDAANAc8YGhWf5FeeQzcHK1PEZsqAM-V4ctXHRvW-uc","je":1,"sstu":1796113264624965,"si":"CMaK9ajjsZgDFV3-SgAdQacENg","gsc":null,"ei":[5703839,5704621,5706832,5706836,5738513,5738529,5743108,5743124,5776501,5776517,14101306,14101502,14101510,14101534,49472063,49472071,49644015,49644023,49769337,49769345,49822921,49822929,49833462,49833470,49842855,49842863,49924706,49924714,50223641,50223649,50266222,50266230,50273528,50273536,50297076,50297084,50586962,50586970,71079938,71079946,71085241,71085249,71120968,71120976,71376046,71376054,71387889,71387897,71465947,71465955,71528597,71528605,71530083,71530091,71544834,71544842,71546425,71546433,71658040,71658048,71659813,71659821,71689860,71689868,71710040,71710048,71798420,71798436,71825383,71825391,71855010,71855018,71897827,71897835,71960540,71960548,94327671,94327679,94353368,94353376,94386871,94386879,94434257,94434265,94629757,94629765,94692298,94692306,94785229,94785237,94904089,94904097,94918952,94918960,94940194,95087186,95087194,95111985,95111993,95112873,95112881,95314802,95314810,99251983,99251991,99368792,99368800,99402331,99402339,99440853,99440861,99457807,99457815,101492731,101492739,101519280,101519288,101562406,101562414,101575031,101575039,101687117,101687125,101836971,101836979,101837416,101837424,101860667,101860675,101887674,101887682,101889043,101889051,101917185,101917193,101922739,101922880,101933491,101933499,102030642,102030650,102059541,102059549,102070930,102070938,102146687,102146695,102161447,102161455,102178402,102178410,102198282,102198290,102244489,102244497,102280628,102280636,102287284,102287292,102343380,102343388,102402679,102402687,102469860,102469868,102517339,102517344,102548521,102548529,102673375,102685384,102685389,102685929,102685934,102718396,102721209,102721214,102727402,102727407,102761474,102761479,102762315,102762323,102783509,102783517,102787563,102807790,102807798,102867835,102867843,102883758,102883766,102902848,102902856,102903660,102903668,102909750,102909755,102925819,102925827,102926523,102926531,102944189,102944194,102944268,102944273,102944503,102944508,102944582,102944587,102944680,102944685,102944785,102944790,102956685,102956693,102972669,102972677,102988272,102988277,102988402,102988407,102988695,102988700,102988929,102988934,103011418,103011426,103163044,103163052,103276092,103285966,103285974,103286273,103286281,103286444,103286452,103288306,103288314,103289103,103289108,103289273,103289278,103326407,103326415,103343830,103343838,104530130,104573899,104573907,104575332,104575337,104575491,104575496,104575691,104575696,104575894,104615595,104615603,104699504,104699512,104761751,104761759,104794443,104794451,104842348,104842353,104907811,104907819,104976617,104976625,104983169,104983177,105083748,105083756,105087788,105087796,105125317,105125325,105180894,105180902,105283687,105283695,105292835,105292843,105346285,105346293,105360418,105360426,105373824,105373832,105393811,105393819,105439171,105439179,115511323,115511328,115601129,115601137,115626439,115626447,115669258,115669266,115818444,115818449,115821407,115821415,115854768,115854776,115909741,115909749,115955819,115955824,116062700,116062708,116068898,116068906,116176809,116176817,116221334,116221342,116276461,116276469,116282976,116282981,116372477,116372485,116400336,116400344,116416034,116416042,116418147,116418155,116425642,116538516,116538524,116567571,116567576,116609471,116609479,116699509,116699517,116756943,116756951,116783822,116783827,116840681,116840686,116901222,116901230,116901303,116901311,116901695,116901703,116902106,116902114,116902146,116902154,116907270,116907278,116908636,116908644,116909050,116909058,116909411,116909419,116909964,116909972,116910125,116910133,116920064,116920072,116920556,116920564,116929413,116929421,116980487,116980495,116982110,116982118,116982191,116982199,116982753,116982761,117010933,117010941,117223999,117224007,117268957,117268965,117283949,117283954,117286791,117286799,117290330,117290338,117309374,117309382,117410074,117457958,117457966,117503217,117503225,117504383,117504391,117547661,117547669,117668252,117668260,117895900,117895908,118094558,118094563,118098249,118098257,118110574,118110582,118171121,118237135,118237143,118281144,118281152,118285275,118291756,118291764,118367937,118367945,118368676,118368684,118417364,118417372,118484679,118484687,118787883,118787891,118961008,118961016,119022332,119022340,119096461,119096469,119109774,119109782,119208439,119208447,119209377,119346325,119367357,119367362,119528382,119528390,119566028,119566036,119595147,119595155,119605190,119605198,119667272,119667280,119671790,119671798,119771791,119771799,119870000,119870008,120049151,120049159,120050660,120050668,120175627,120175635,120305442,120305450,120493132,120493140,120619846,120619851,120650583,120650591,120730671,120730676,120735852,120735857,120773177,120773182,120797077,120797085,120812978,120900452,120900460,120982382,120982390,121064904,121064909,121110331,121110336,121123431,121123436,121172911,121191812,121191820,121286207,121286215,121346120,121346125,121372721,121377918,121377926,121381303,121381308,121381960,121383007,121406244,121406252,121431603,121431611,121442235,121442240,123364527,123364613,123364618,123399756,123399764,123433002,123433018,123690974,123690990,123769303,123769311,123948585,123948593,123948921,123948929,123949091,123949099,123949341,123949349,123949671,123949679,124018937,124018945,124129180,124129248],"crc":0,"cvi":[]},"docs-ccdil":false,"docs-eil":true,"info_params":{},"buildLabel":"editors.sites-viewer-frontend_20261118.02_p0","docs-show_debug_info":false,"atari-jefp":"/_/view/jserror","docs-jern":"view","atari-rhpp":"/_/view","docs-ciusdft":false,"docs-ecuach":false,"docs-cclt":2033,"docs-ecci":true,"docs-esi":false,"docs-efypr":true,"docs-eyprp":true,"docs-li":"104240","docs-trgthnt":"","docs-etmhn":false,"docs-thnt":"","docs-hdet":["nMX17M8pQ0kLUkpsP190WPbQDRJQ","17hED8kG50kLUkpsP190TThQn3DA","BDNZR4PXx0kLUkpsP190SJtNPkYt","Etj5wJCQk0kLUkpsP190NwiL8UMa","xCLbbDUPA0kLUkpsP190XkGJiPUm","2NUkoZehW0kLUkpsP190UUNLiXW9","yuvYtd5590kLUkpsP190Qya5K4UR","ZH4rzt2uk0kLUkpsP190UDkF5Bkq","uQUQhn57A0kLUkpsP190WHoihP41","93w8zoRF70kLUkpsP190TxXbtSeV","fAPatjr1X0kLUkpsP190SaRjNRjw","T4vgqqjK70kLUkpsP190ScPehgAW","JyFR2tYWZ0kLUkpsP190Rn3HzkxT","ufXj7vmeJ0kLUkpsP190QURhvJn2","KFks7UeZ30kLUkpsP190UUMR6cvh","LcTa6EjeC0kLUkpsP190RKgvW5qi","s3UFcjGjt0kLUkpsP190Z45ftWRr","o99ewBQXy0kLUkpsP190Nq2qr6tf","PHVyy5uSS0kLUkpsP190SUsYo8gQ","yZn21akid0iSFTCbiEB0WPiGEST3","h2TtqzmQF0kLUkpsP190YPJiQt7p","MZi9vb5UC0kLUkpsP190ReUhvVjy","dSR6SPjB80kLUkpsP190Y3xHa9qA","Bz6B7VmLu0kLUkpsP190W3FeobP7","AiLoubzsd0kLUkpsP190XtYNPgYT","2J3DVQoVh0kLUkpsP190R5wShSrC","MLmbZasLS0kLUkpsP190YHf6Zjsf","LjsdWFqUn0kLUkpsP190TwXBLtsw","S1T4ezMsZ0kLUkpsP190U6GfQUxi","LwAAPYPwi0kLUkpsP190TR4aaiFR","zZpS7TtwA0kLUkpsP190SJfhmHn8","LqadmuFLc0kLUkpsP190VqMgRe9G","6t7XcXcN50kLUkpsP190RiQUG9W5","PyRpJWvnF0kLUkpsP190X6czxBQU","oiu5UhKXt0kLUkpsP190XWFatA4U","MbCqiCTik0kLUkpsP190XpDkFpKL","m3m67mpQU0kLUkpsP190RpzeM6tt","WKyXQmUiJ0kLUkpsP190WtAghmdt","Nf2nd9NhF0kLUkpsP190REtRKaUF","fjqF9C7Mg0kLUkpsP190WGtWAuX2","cb1fdvu6p0kLUkpsP190U5AywQpZ","43PL8e9wN0kLUkpsP190PfUhabvT","q4iJ7XzP90kLUkpsP190TZxmiBwc","n7KMJ1qFh0kLUkpsP190QMptD4uS","gdXR6HiZh0kLUkpsP190TjP3jZNf","N5u4VeWhx0iSFTCbiEB0VUTNdX6g","XM16tjwrD0iSFTCbiEB0NfzvTeuU","ybYTJk1eD0iSFTCbiEB0QV4rkzSF","TgXar1TSG0iSFTCbiEB0SsXMaKuP","JYfGDkExa0iSFTCbiEB0TTQnEDtH","2i9JBUZ3w0iSFTCbiEB0RytbUoNq","pgvTVXNKa0iSFTCbiEB0ShqmBTMR","NsVnd81bW0iSFTCbiEB0RhcXEK9M","rTQirATnb0iSFTCbiEB0W5cPcA7D","wNyww2Syr0iSFTCbiEB0Pzsbemba","DVdpfbqGj0iSFTCbiEB0RP4dMdFg","WKN3dsuG20iSFTCbiEB0NtEYhMK7","S5iPRteXX0iSFTCbiEB0YkMazE6h","6hmou1AcB0iSFTCbiEB0R9rZWXdz","wvo4NcLUj0iSFTCbiEB0Tt7mcVxE","rMLvYG5Cd0iSFTCbiEB0VMB6o5sk","EnxXFzAMR0iSFTCbiEB0NxWnFJEU","4SFrbzo420iSFTCbiEB0W7wu3rzt","Nr7mDWodK0iSFTCbiEB0Ruynrudk","pSnfxxWWp0iSFTCbiEB0RaiP6PBc","WMpW1Q5dP0iSFTCbiEB0WLWPn6Po","jcCQV72Dw0iSFTCbiEB0XjAwaUST","q1LkrPa7u0iSFTCbiEB0VHo7zVhn","rTcCMw3BM0mHq3jmV6o0RHeAExRK","HUYzfGVRa0mHq3jmV6o0Uxe2caXK","1XYMmM1Cu0mHq3jmV6o0Z3pEi8xm","xHhMJiXiV0mHq3jmV6o0WB8WinyM","xwSFpxEiU0mHq3jmV6o0PcnvcKmd","4MBkBg26q0mHq3jmV6o0QeKPRMpY","y5g8iW2T80mHq3jmV6o0Nr8SAj4C","W9YRKy3Lb0iSFTCbiEB0Xfs1EfPr","Ed3nhrN8D0iSFTCbiEB0RN4bJ53y","zxDKY7PC10iSFTCbiEB0UDYPJwDZ","bhEyDmbwi0mHq3jmV6o0TngCF1v2","6rKYZ6uHA0mHq3jmV6o0TeDZjgB8","71Deousgx0mHq3jmV6o0WXBQiyzi","sVEZbUAa70mHq3jmV6o0TNq1M7FF","8ZPFZT5nG0mHq3jmV6o0PJ5yoVh4","LDuvzP2Bd0mHq3jmV6o0TwNPVpW8","P55v8p4Lk0mHq3jmV6o0VjggjHMV","QqnZoz9ko0mHq3jmV6o0QskzBcHn","Nq8mdjdGg0mHq3jmV6o0WShxQA39","iQNA6mEJy0mHq3jmV6o0Q2iGT9fW","sNcbk2hJ80mHq3jmV6o0VbqaovQb","Th1mzDL8q0mHq3jmV6o0Sm16yc1b","6nr31z9Wv0mERqSGkGf0VhuvAXWC","RLHeYNm410mERqSGkGf0Y817EUFK","vmx68XtfJ0mERqSGkGf0RCUBfsQr","687J7yD1q0mERqSGkGf0RVmMYHo1","qwhWQy8Zi0mERqSGkGf0W2tdypUF","wF8Sk241e0mERqSGkGf0YNtN6gpV","ijUhdx2QN0mERqSGkGf0TSD26iBJ","3iBLaMnuG0mERqSGkGf0VdY8XuLS","cFR77YEGo0iSFTCbiEB0PcMDWjX2","evUYuNCS80mERqSGkGf0Psi8j3Dw","soWncRV7C0mERqSGkGf0PZheXrWA","TvjoiCaar0mERqSGkGf0S9qS5adj","txL54xWLC0mERqSGkGf0XoEGTvCu","MP3EsW1un0mERqSGkGf0QDkfTxat","N1q4Y3fqz0mERqSGkGf0W1oPWWoc","pnKWhXiJi0mERqSGkGf0RDJejrBm","uLoGBsxEp0mERqSGkGf0Umz4HBC5","zu73Bdvrn0mERqSGkGf0P7FS5ZnG","KwaNot15n0mERqSGkGf0UnBhGVoK","eCHWxyhvo0mERqSGkGf0RJfZmQ1f","aWZA9kUWi0mERqSGkGf0RtY99iNR","ffZmMGtYT0suK1NZr2K0QUxSzEMN","NagbcZWyB0suK1NZr2K0SJmfmJ3n","KMcLKvubv0suK1NZr2K0PLMUJ7zr","a13ejFS5i0suK1NZr2K0WzewY5tP","pZ1hXv7ve0suK1NZr2K0U5qoNhyU","pwLDucJZU0ezFcgqx310NgtmYpbV","TCKDVQ6J0Bn3gbW4AcZC0PQKypCa","Z7vabQzZ0Bn3gbW4AcZC0TfvmSab","UUNcLtsso0mERqSGkGf0Uwg2tMZa","fznmScpy0Bn3gbW4AcZC0Vie7eK1","6GS1wg3f0Bn3gbW4AcZC0Sr5APMj","wYCZkqoz10fBWirfAym0S1sADKbJ"],"docs-hunds":false,"docs-hae":"PROD","docs-ehn":false,"docs-epq":true,"docs-upap":"/_/view/prefs","docs-eupub":true}; _docs_flag_cek= null ; if (window['DOCS_timing']) {DOCS_timing['ifdld']=new Date().getTime();}</script><meta name="viewport" content="width=device-width, initial-scale=1"><meta http-equiv="X-UA-Compatible" content="IE=edge"><meta name="referrer" content="origin"><link rel="icon" href="https://www.gstatic.com/images/branding/productlogos/sites_2026/v3/ico/sites_2026_64dp.ico"><meta property="og:title" content="Full Page Embed"><meta property="og:type" content="website"><meta property="og:url" content="https://sites.google.com/view/priyanshu-music-web-player/full-page-embed"><meta itemprop="name" content="Full Page Embed"><meta itemprop="url" content="https://sites.google.com/view/priyanshu-music-web-player/full-page-embed"><meta itemprop="thumbnailUrl" content="https://sites.google.com/sitesv-images-rt/APXyLQczbOWLoL8trW-vKyiwsFK6krUguxEubm5U0Zs_C_9bqAbn3L9HLraeSLsjyxruNOYWYpZuFIGnsPZ4FhRsvuh66HpEZlAVO4Pw6l38fi16X9ZEp5Ye_1FucN5KigZAPZfFo3Q6XLAXn3AsKhUyRuzjhG9agYKJVLf46os43Gc1HM392sGiwUGIfUQqbAg=w16383"><meta itemprop="image" content="https://sites.google.com/sitesv-images-rt/APXyLQczbOWLoL8trW-vKyiwsFK6krUguxEubm5U0Zs_C_9bqAbn3L9HLraeSLsjyxruNOYWYpZuFIGnsPZ4FhRsvuh66HpEZlAVO4Pw6l38fi16X9ZEp5Ye_1FucN5KigZAPZfFo3Q6XLAXn3AsKhUyRuzjhG9agYKJVLf46os43Gc1HM392sGiwUGIfUQqbAg=w16383"><meta itemprop="imageUrl" content="https://sites.google.com/sitesv-images-rt/APXyLQczbOWLoL8trW-vKyiwsFK6krUguxEubm5U0Zs_C_9bqAbn3L9HLraeSLsjyxruNOYWYpZuFIGnsPZ4FhRsvuh66HpEZlAVO4Pw6l38fi16X9ZEp5Ye_1FucN5KigZAPZfFo3Q6XLAXn3AsKhUyRuzjhG9agYKJVLf46os43Gc1HM392sGiwUGIfUQqbAg=w16383"><meta property="og:image" content="https://sites.google.com/sitesv-images-rt/APXyLQczbOWLoL8trW-vKyiwsFK6krUguxEubm5U0Zs_C_9bqAbn3L9HLraeSLsjyxruNOYWYpZuFIGnsPZ4FhRsvuh66HpEZlAVO4Pw6l38fi16X9ZEp5Ye_1FucN5KigZAPZfFo3Q6XLAXn3AsKhUyRuzjhG9agYKJVLf46os43Gc1HM392sGiwUGIfUQqbAg=w16383"><link href="https://fonts.googleapis.com/css?family=Montserrat%3A400%2C700%7COpen%20Sans%3A400%2C400italic%2C700%2C700italic&display=swap" rel="stylesheet" nonce="v9GU1erRFkbsw_L5JEILaQ"><link href="https://fonts.googleapis.com/css?family=Google+Sans:400,500|Roboto:300,400,500,700|Source+Code+Pro:400,700&display=swap" rel="stylesheet" nonce="v9GU1erRFkbsw_L5JEILaQ"><link rel="stylesheet" href="https://www.gstatic.com/_/atari/_/ss/k=atari.vw.HAfJcAU9Ghg.L.X.O/am=AAAAAAOA/d=1/rs=AGEqA5nyPCBdXA0SuaYCqMNt-v0REhFUGA" data-id="_cl" nonce="v9GU1erRFkbsw_L5JEILaQ"><script nonce="t5QT6j54aipWTe2EOTmKFA"></script><title>Full Page Embed</title><style jsname="ptDGoc" nonce="v9GU1erRFkbsw_L5JEILaQ">.M63kCb{background-color: rgba(255,255,255,1);}.OUGEr{color: rgba(33,33,33,1);}.duRjpb .OUGEr{color: rgba(33,33,33,1);}.JYVBee .OUGEr{color: rgba(33,33,33,1);}.OmQG5e .OUGEr{color: rgba(33,33,33,1);}.iwQgFb{background-color: rgba(0,0,0,0.150000006);}.ySLm4c{font-family: 'Open Sans', sans-serif;}.CbiMKe{background-color: rgba(48,48,51,1);}.qeLZfd .zfr3Q{color: rgba(33,33,33,1);}.qeLZfd .qnVSj{color: rgba(33,33,33,1);}.qeLZfd .Glwbz{color: rgba(33,33,33,1);}.qeLZfd .dhtgD:hover{color: rgba(33,33,33,0.8500000238);}.qeLZfd .iwQgFb{background-color: rgba(0,0,0,0.150000006);}.qeLZfd .OUGEr{color: rgba(33,33,33,1);}.qeLZfd:before{background-color: rgba(225,223,219,1); display: block;}.lQAHbd .zfr3Q{color: rgba(225,223,219,1);}.lQAHbd .qnVSj{color: rgba(225,223,219,1);}.lQAHbd .Glwbz{color: rgba(225,223,219,1);}.lQAHbd .duRjpb{color: rgba(187,183,175,1);}.lQAHbd .qLrapd{color: rgba(187,183,175,1);}.lQAHbd .JYVBee{color: rgba(187,183,175,1);}.lQAHbd .aHM7ed{color: rgba(187,183,175,1);}.lQAHbd .OmQG5e{color: rgba(187,183,175,1);}.lQAHbd .NHD4Gf{color: rgba(187,183,175,1);}.lQAHbd .dhtgD:hover{color: rgba(255,255,255,0.5);}.lQAHbd .iwQgFb{background-color: rgba(255,255,255,0.150000006);}.lQAHbd .OUGEr{color: rgba(225,223,219,1);}.lQAHbd .duRjpb .OUGEr{color: rgba(187,183,175,1);}.lQAHbd .JYVBee .OUGEr{color: rgba(187,183,175,1);}.lQAHbd .OmQG5e .OUGEr{color: rgba(187,183,175,1);}.lQAHbd .CbiMKe{background-color: rgba(255,255,255,1);}.lQAHbd:before{background-color: rgba(48,48,51,1); display: block;}.cJgDec .zfr3Q{color: rgba(225,223,219,1);}.cJgDec .zfr3Q .OUGEr{color: rgba(225,223,219,1);}.cJgDec .qnVSj{color: rgba(225,223,219,1);}.cJgDec .Glwbz{color: rgba(225,223,219,1);}.cJgDec .qLrapd{color: rgba(225,223,219,1);}.cJgDec .aHM7ed{color: rgba(225,223,219,1);}.cJgDec .NHD4Gf{color: rgba(225,223,219,1);}.cJgDec .IFuOkc:before{background-color: rgba(33,33,33,1); opacity: 0; display: block;}.O13XJf{height: 360px; padding-bottom: 60px; padding-top: 60px;}.O13XJf .IFuOkc{background-color: rgba(48,48,51,1); background-image: url(https://ssl.gstatic.com/atari/images/label-maker-header-cropped.jpg);}.nyKByd.O13XJf .IFuOkc:after{background-color: transparent; opacity: 0.3; display: block;}.O13XJf .IFuOkc:before{background-color: rgba(33,33,33,1); opacity: 0.5; display: block;}.O13XJf .zfr3Q{color: rgba(255,255,255,1);}.O13XJf .qnVSj{color: rgba(255,255,255,1);}.O13XJf .Glwbz{color: rgba(255,255,255,1);}.O13XJf .duRjpb{color: rgba(255,255,255,1);}.O13XJf .qLrapd{color: rgba(255,255,255,1);}.O13XJf .JYVBee{color: rgba(255,255,255,1);}.O13XJf .aHM7ed{color: rgba(255,255,255,1);}.O13XJf .OmQG5e{color: rgba(255,255,255,1);}.O13XJf .NHD4Gf{color: rgba(255,255,255,1);}.O13XJf .lkHyyc:before{border-color: rgba(255,255,255,1); border-radius: 20px; border-style: solid; border-width: 8px; display: block;}.tpmmCb .zfr3Q{color: rgba(48,48,51,1);}.tpmmCb .zfr3Q .OUGEr{color: rgba(48,48,51,1);}.tpmmCb .qnVSj{color: rgba(48,48,51,1);}.tpmmCb .Glwbz{color: rgba(48,48,51,1);}.tpmmCb .qLrapd{color: rgba(48,48,51,1);}.tpmmCb .aHM7ed{color: rgba(48,48,51,1);}.tpmmCb .NHD4Gf{color: rgba(48,48,51,1);}.tpmmCb .IFuOkc:before{background-color: rgba(255,255,255,1); display: block;}.tpmmCb .lkHyyc:before{border-color: rgba(48,48,51,1); display: block;}.tpmmCb .Wew9ke{fill: rgba(48,48,51,1);}.dhtgD:hover{color: rgba(33,33,33,0.6999999881);}.dhtgD:active{color: rgba(33,33,33,0.6999999881);}.Zjiec{color: rgba(192,189,184,1); font-family: Montserrat, sans-serif; font-size: 20pt; font-weight: 700; letter-spacing: 0px; line-height: 1.33; padding-bottom: 24px; padding-left: 48px; padding-right: 24px; padding-top: 13px;}.XMyrgf{margin-top: 0px; margin-left: 48px; margin-bottom: 24px; margin-right: 24px;}.TlfmSc{color: rgba(255,255,255,1); font-family: Montserrat, sans-serif; font-size: 18pt; font-weight: 700; letter-spacing: 0px;}.Mz8gvb{color: rgba(255,255,255,1);}.zDUgLc{background-color: rgba(27,27,27,1);}.QTKDff.chg4Jd:focus{background-color: rgba(255,255,255,0.1199999973);}.YTv4We{color: rgba(192,189,184,1);}.YTv4We:hover:before{background-color: rgba(255,255,255,0.1199999973); display: block;}.YTv4We.chg4Jd:focus:before{border-color: rgba(255,255,255,0.3600000143); display: block;}.eWDljc{background-color: rgba(27,27,27,1);}.eWDljc .hDrhEe{padding-left: 8px;}.ZXW7w{color: rgba(189,189,189,1); opacity: 1;}.PsKE7e{color: rgba(189,189,189,1); font-family: 'Open Sans', sans-serif; font-size: 11pt; font-weight: 400;}.lhZOrc{background-color: rgba(58,57,56,1); color: rgba(225,223,219,1); font-weight: 700;}.hDrhEe:hover{color: rgba(255,255,255,1);}.M9vuGd{color: rgba(225,223,219,1); font-weight: 700;}.jgXgSe:hover{color: rgba(255,255,255,1);}.j10yRb:hover{color: rgba(255,255,255,1);}.j10yRb.chg4Jd:focus:before{border-color: rgba(255,255,255,0.3600000143); display: block;}.tCHXDc{color: rgba(189,189,189,1);}.iWs3gf.chg4Jd:focus{background-color: rgba(189,189,189,0.1199999973);}.wgxiMe{background-color: rgba(27,27,27,1);}.fOU46b .TlfmSc{color: rgba(255,255,255,1);}.fOU46b .KJll8d{background-color: rgba(255,255,255,1);}.fOU46b .Mz8gvb{color: rgba(255,255,255,1);}.fOU46b .Mz8gvb.chg4Jd:focus:before{border-color: rgba(255,255,255,1); display: block;}.fOU46b .qV4dIc{color: rgba(255,255,255,0.8700000048);}.fOU46b .jgXgSe:hover{color: rgba(255,255,255,1);}.fOU46b .M9vuGd{color: rgba(255,255,255,1);}.fOU46b .tCHXDc{color: rgba(255,255,255,0.8700000048);}.fOU46b .iWs3gf.chg4Jd:focus{background-color: rgba(255,255,255,0.1199999973);}.fOU46b .G8QRnc .Mz8gvb{color: rgba(0,0,0,0.8000000119);}.fOU46b .G8QRnc .Mz8gvb.chg4Jd:focus:before{border-color: rgba(0,0,0,0.8000000119); display: block;}.fOU46b .G8QRnc .ZXW7w{color: rgba(0,0,0,0.8000000119);}.fOU46b .G8QRnc .TlfmSc{color: rgba(0,0,0,0.8000000119);}.fOU46b .G8QRnc .KJll8d{background-color: rgba(0,0,0,0.8000000119);}.fOU46b .G8QRnc .qV4dIc{color: rgba(0,0,0,0.6399999857);}.fOU46b .G8QRnc .jgXgSe:hover{color: rgba(0,0,0,0.8199999928);}.fOU46b .G8QRnc .M9vuGd{color: rgba(0,0,0,0.8199999928);}.fOU46b .G8QRnc .tCHXDc{color: rgba(0,0,0,0.6399999857);}.fOU46b .G8QRnc .iWs3gf.chg4Jd:focus{background-color: rgba(0,0,0,0.1199999973);}.fOU46b .usN8rf .Mz8gvb{color: rgba(0,0,0,0.8000000119);}.fOU46b .usN8rf .Mz8gvb.chg4Jd:focus:before{border-color: rgba(0,0,0,0.8000000119); display: block;}.fOU46b .usN8rf .ZXW7w{color: rgba(0,0,0,0.8000000119);}.fOU46b .usN8rf .TlfmSc{color: rgba(0,0,0,0.8000000119);}.fOU46b .usN8rf .KJll8d{background-color: rgba(0,0,0,0.8000000119);}.fOU46b .usN8rf .qV4dIc{color: rgba(0,0,0,0.6399999857);}.fOU46b .usN8rf .jgXgSe:hover{color: rgba(0,0,0,0.8199999928);}.fOU46b .usN8rf .M9vuGd{color: rgba(0,0,0,0.8199999928);}.fOU46b .usN8rf .tCHXDc{color: rgba(0,0,0,0.6399999857);}.fOU46b .usN8rf .iWs3gf.chg4Jd:focus{background-color: rgba(0,0,0,0.1199999973);}.fOU46b .aCIEDd .qV4dIc{color: rgba(33,33,33,1);}.fOU46b .aCIEDd .TlfmSc{color: rgba(33,33,33,1);}.fOU46b .aCIEDd .KJll8d{background-color: rgba(33,33,33,1);}.fOU46b .aCIEDd .ZXW7w{color: rgba(33,33,33,1);}.fOU46b .aCIEDd .jgXgSe:hover{color: rgba(33,33,33,1); opacity: 0.82;}.fOU46b .aCIEDd .Mz8gvb{color: rgba(33,33,33,1);}.fOU46b .aCIEDd .tCHXDc{color: rgba(33,33,33,1);}.fOU46b .aCIEDd .iWs3gf.chg4Jd:focus{background-color: rgba(33,33,33,0.1199999973);}.fOU46b .a3ETed .qV4dIc{color: rgba(225,223,219,1);}.fOU46b .a3ETed .TlfmSc{color: rgba(225,223,219,1);}.fOU46b .a3ETed .KJll8d{background-color: rgba(225,223,219,1);}.fOU46b .a3ETed .ZXW7w{color: rgba(225,223,219,1);}.fOU46b .a3ETed .jgXgSe:hover{color: rgba(225,223,219,1); opacity: 0.82;}.fOU46b .a3ETed .Mz8gvb{color: rgba(225,223,219,1);}.fOU46b .a3ETed .tCHXDc{color: rgba(225,223,219,1);}.fOU46b .a3ETed .iWs3gf.chg4Jd:focus{background-color: rgba(225,223,219,0.1199999973);}@media only screen and (min-width: 1280px){.XeSM4.b2Iqye.fOU46b .LBrwzc .tCHXDc{color: rgba(255,255,255,0.8700000048);}}.XeSM4.b2Iqye.fOU46b .LBrwzc .iWs3gf.chg4Jd:focus{background-color: rgba(255,255,255,0.1199999973);}@media only screen and (min-width: 1280px){.KuNac.b2Iqye.fOU46b .tCHXDc{color: rgba(0,0,0,0.6399999857);}}.KuNac.b2Iqye.fOU46b .iWs3gf.chg4Jd:focus{background-color: rgba(0,0,0,0.1199999973);}.fOU46b .zDUgLc{opacity: 0;}.LBrwzc .ZXW7w{color: rgba(0,0,0,1);}.LBrwzc .KJll8d{background-color: rgba(0,0,0,1);}.GBy4H .ZXW7w{color: rgba(255,255,255,1);}.GBy4H .KJll8d{background-color: rgba(255,255,255,1);}.eBSUbc{background-color: rgba(27,27,27,1); color: rgba(255,255,255,0.6999999881);}.BFDQOb:hover{color: rgba(225,223,219,1);}.ImnMyf{background-color: rgba(255,255,255,1); color: rgba(33,33,33,1);}.Vs12Bd{background-color: rgba(225,223,219,1); color: rgba(33,33,33,1);}.S5d9Rd{background-color: rgba(48,48,51,1); color: rgba(225,223,219,1);}.zfr3Q{color: rgba(33,33,33,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; font-weight: 400; line-height: 1.75; margin-top: 15px;}.qnVSj{color: rgba(33,33,33,1);}.Glwbz{color: rgba(33,33,33,1);}.duRjpb{color: rgba(33,33,33,1); font-family: Montserrat, sans-serif; font-size: 29pt; font-weight: 700; letter-spacing: -1px; line-height: 1.44; margin-top: 25px;}.Ap4VC{margin-bottom: -20px;}.qLrapd{color: rgba(33,33,33,1);}.JYVBee{color: rgba(33,33,33,1); font-family: Montserrat, sans-serif; font-size: 20pt; font-weight: 400; line-height: 1.56; margin-top: 10px;}.CobnVe{margin-bottom: -10px;}.aHM7ed{color: rgba(33,33,33,1);}.OmQG5e{color: rgba(33,33,33,1); font-family: 'Open Sans', sans-serif; font-size: 13pt; font-weight: 700; line-height: 1.75; margin-top: 16px;}.GV3q8e{margin-bottom: -16px;}.NHD4Gf{color: rgba(33,33,33,1);}.LB7kq .duRjpb{font-size: 54pt; font-weight: 700; letter-spacing: -0.6px; line-height: 1.11; margin-top: 35px;}.LB7kq .lkHyyc{padding-bottom: 44px; padding-left: 56px; padding-right: 56px; padding-top: 44px;}@media only screen and (min-width: 480px) and (max-width: 767px){.LB7kq .lkHyyc{padding-bottom: 30px; padding-top: 30px;}}@media only screen and (max-width: 479px){.LB7kq .lkHyyc{padding-bottom: 20px; padding-left: 10px; padding-right: 10px; padding-top: 20px;}}.LB7kq .JYVBee{font-size: 38pt; font-weight: 400; letter-spacing: -1px; line-height: 1.11; margin-top: 20px;}@media only screen and (max-width: 479px){.LB7kq .duRjpb{font-size: 35pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.LB7kq .duRjpb{font-size: 46pt;}}@media only screen and (max-width: 479px){.LB7kq .JYVBee{font-size: 26pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.LB7kq .JYVBee{font-size: 33pt;}}.O13XJf{height: 360px; padding-bottom: 60px; padding-top: 60px;}@media only screen and (min-width: 480px) and (max-width: 767px){.O13XJf{height: 320px; padding-bottom: 60px; padding-top: 60px;}}@media only screen and (max-width: 479px){.O13XJf{height: 250px; padding-bottom: 55px; padding-top: 55px;}}.SBrW1{height: 540px;}@media only screen and (min-width: 480px) and (max-width: 767px){.SBrW1{height: 540px;}}@media only screen and (max-width: 479px){.SBrW1{height: 400px;}}.Wew9ke{fill: rgba(225,223,219,1);}.gk8rDe{height: 200px; padding-bottom: 46px; padding-top: 60px;}.gk8rDe .zfr3Q{color: rgba(0,0,0,1);}.gk8rDe .duRjpb{color: rgba(33,33,33,1); font-size: 40pt;}.gk8rDe .qLrapd{color: rgba(33,33,33,1);}.gk8rDe .JYVBee{color: rgba(33,33,33,1); font-size: 27pt; line-height: 1.35; margin-top: 10px;}.gk8rDe .aHM7ed{color: rgba(33,33,33,1);}.gk8rDe .OmQG5e{color: rgba(33,33,33,1);}.gk8rDe .NHD4Gf{color: rgba(33,33,33,1);}.gk8rDe .lkHyyc{padding-bottom: 0; padding-top: 0;}@media only screen and (max-width: 479px){.gk8rDe .duRjpb{font-size: 27pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.gk8rDe .duRjpb{font-size: 34pt;}}@media only screen and (max-width: 479px){.gk8rDe .JYVBee{font-size: 20pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.gk8rDe .JYVBee{font-size: 24pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.gk8rDe{padding-top: 45px;}}@media only screen and (max-width: 479px){.gk8rDe{padding-bottom: 0px; padding-top: 30px;}}.dhtgD{text-decoration: underline;}.JzO0Vc{background-color: rgba(27,27,27,1); width: 250px;}@media only screen and (min-width: 1280px){.JzO0Vc{border-color: rgba(0,0,0,0.150000006); border-right-style: solid; border-right-width: 1px; padding-top: 57px;}}.TlfmSc{font-family: Montserrat, sans-serif; font-size: 18pt; font-weight: 700; letter-spacing: 0px;}.PsKE7e{font-family: 'Open Sans', sans-serif; font-size: 11pt;}.IKA38e{line-height: 1.42;}.hDrhEe{padding-bottom: 13px; padding-top: 13px;}.hDrhEe.chg4Jd:focus{background-color: rgba(48,255,255,0.0599999987);}.qV4dIc{border-radius: 4px;}.lhZOrc{font-weight: 700;}.zDUgLc{opacity: 1;}.QmpIrf{background-color: rgba(48,48,51,1); border-color: rgba(225,223,219,1); color: rgba(225,223,219,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.xkUom{border-color: rgba(48,48,51,1); color: rgba(48,48,51,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.xkUom:hover{background-color: rgba(48,48,51,0.1000000015);}.KjwKmc{color: rgba(48,48,51,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px; line-height: 22px;}.KjwKmc:hover{background-color: rgba(48,48,51,0.1000000015);}.lQAHbd .QmpIrf{background-color: rgba(255,255,255,1); border-color: rgba(33,33,33,1); color: rgba(33,33,33,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.lQAHbd .xkUom{border-color: rgba(255,255,255,1); color: rgba(255,255,255,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.lQAHbd .xkUom:hover{background-color: rgba(255,255,255,0.1000000015);}.lQAHbd .KjwKmc{color: rgba(255,255,255,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.lQAHbd .KjwKmc:hover{background-color: rgba(255,255,255,0.1000000015);}.lQAHbd .Mt0nFe{border-color: rgba(255,255,255,0.200000003);}.cJgDec .QmpIrf{background-color: rgba(255,255,255,1); border-color: rgba(33,33,33,1); color: rgba(33,33,33,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.cJgDec .xkUom{border-color: rgba(255,255,255,1); color: rgba(255,255,255,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.cJgDec .xkUom:hover{background-color: rgba(255,255,255,0.1000000015);}.cJgDec .KjwKmc{color: rgba(255,255,255,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.cJgDec .KjwKmc:hover{background-color: rgba(255,255,255,0.1000000015);}.tpmmCb .QmpIrf{background-color: rgba(255,255,255,1); border-color: rgba(33,33,33,1); color: rgba(33,33,33,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.tpmmCb .xkUom{border-color: rgba(48,48,51,1); color: rgba(48,48,51,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.tpmmCb .xkUom:hover{background-color: rgba(48,48,51,0.1000000015);}.tpmmCb .KjwKmc{color: rgba(48,48,51,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.tpmmCb .KjwKmc:hover{background-color: rgba(48,48,51,0.1000000015);}.gk8rDe .QmpIrf{background-color: rgba(48,48,51,1); border-color: rgba(225,223,219,1); color: rgba(225,223,219,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.gk8rDe .xkUom{border-color: rgba(48,48,51,1); color: rgba(48,48,51,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.gk8rDe .xkUom:hover{background-color: rgba(48,48,51,0.1000000015);}.gk8rDe .KjwKmc{color: rgba(48,48,51,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.gk8rDe .KjwKmc:hover{background-color: rgba(48,48,51,0.1000000015);}.O13XJf .QmpIrf{background-color: rgba(255,255,255,1); border-color: rgba(33,33,33,1); color: rgba(33,33,33,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.O13XJf .xkUom{border-color: rgba(255,255,255,1); color: rgba(255,255,255,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.O13XJf .xkUom:hover{background-color: rgba(255,255,255,0.1000000015);}.O13XJf .KjwKmc{color: rgba(255,255,255,1); font-family: 'Open Sans', sans-serif; font-size: 12pt; line-height: 22px;}.O13XJf .KjwKmc:hover{background-color: rgba(255,255,255,0.1000000015);}.Y4CpGd{font-family: 'Open Sans', sans-serif; font-size: 12pt;}.CMArNe{background-color: rgba(225,223,219,1);}.TMjjoe{font-family: Montserrat, sans-serif; font-size: 9pt; line-height: 1.2; margin-top: 0px;}.iwQgFb{height: 3px; margin-top: 8px;}.LBrwzc .TlfmSc{color: rgba(0,0,0,0.8000000119);}.LBrwzc .YTv4We{color: rgba(0,0,0,0.8000000119);}.LBrwzc .YTv4We.chg4Jd:focus:before{border-color: rgba(0,0,0,0.8000000119); display: block;}.LBrwzc .Mz8gvb{color: rgba(0,0,0,0.8000000119);}.LBrwzc .tCHXDc{color: rgba(0,0,0,0.6399999857);}.LBrwzc .iWs3gf.chg4Jd:focus{background-color: rgba(0,0,0,0.1199999973);}.LBrwzc .wgxiMe{background-color: rgba(255,255,255,1);}.LBrwzc .qV4dIc{color: rgba(0,0,0,0.6399999857);}.LBrwzc .M9vuGd{color: rgba(0,0,0,0.8000000119);}.LBrwzc .Zjiec{color: rgba(0,0,0,0.6399999857);}.LBrwzc .IKA38e{color: rgba(0,0,0,0.6399999857);}.LBrwzc .eBSUbc{color: rgba(0,0,0,0.6399999857);}.LBrwzc .hDrhEe:hover{color: rgba(0,0,0,0.8000000119);}.LBrwzc .jgXgSe:hover{color: rgba(0,0,0,0.8000000119);}.LBrwzc .M9vuGd:hover{color: rgba(0,0,0,0.8000000119);}.LBrwzc .j10yRb:hover{color: rgba(0,0,0,0.8000000119);}.LBrwzc .zDUgLc{border-bottom-color: rgba(204,204,204,1); border-bottom-width: 1px; border-bottom-style: solid;}.GBy4H .Mz8gvb{color: rgba(255,255,255,1);}.GBy4H .YTv4We.chg4Jd:focus:before{border-color: rgba(255,255,255,1); display: block;}.lhZOrc.IKA38e{color: rgba(225,223,219,1);}.lhZOrc.IKA38e .hDrhEe:hover{color: rgba(255,255,255,1);}.fOU46b .LBrwzc .zDUgLc{opacity: 1; border-bottom-style: none;}.fOU46b .GBy4H .zDUgLc{opacity: 1;}.XeSM4.G9Qloe.fOU46b .LBrwzc .tCHXDc{color: rgba(0,0,0,0.6399999857);}.XeSM4.G9Qloe.fOU46b .LBrwzc .iWs3gf.chg4Jd:focus{background-color: rgba(0,0,0,0.1199999973);}.QcmuFb{padding-left: 20px;}.vDPrib{padding-left: 40px;}.TBDXjd{padding-left: 60px;}.bYeK8e{padding-left: 80px;}.CuqSDe{padding-left: 100px;}.Havqpe{padding-left: 120px;}.JvDrRe{padding-left: 140px;}.o5lrIf{padding-left: 160px;}.yOJW7c{padding-left: 180px;}.rB8cye{padding-left: 200px;}.RuayVd{padding-right: 20px;}.YzcKX{padding-right: 40px;}.reTV0b{padding-right: 60px;}.vSYeUc{padding-right: 80px;}.PxtZIe{padding-right: 100px;}.ahQMed{padding-right: 120px;}.rzhcXb{padding-right: 140px;}.PBhj0b{padding-right: 160px;}.TlN46c{padding-right: 180px;}.GEdNnc{padding-right: 200px;}@media only screen and (min-width: 1280px){.yxgWrb{margin-left: 250px;}}@media only screen and (max-width: 479px){.Zjiec{font-size: 16pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.Zjiec{font-size: 18pt;}}@media only screen and (max-width: 479px){.TlfmSc{font-size: 15pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.TlfmSc{font-size: 17pt;}}@media only screen and (max-width: 479px){.PsKE7e{font-size: 11pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.PsKE7e{font-size: 11pt;}}@media only screen and (max-width: 479px){.duRjpb{font-size: 21pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.duRjpb{font-size: 26pt;}}@media only screen and (max-width: 479px){.JYVBee{font-size: 16pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.JYVBee{font-size: 18pt;}}@media only screen and (max-width: 479px){.OmQG5e{font-size: 13pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.OmQG5e{font-size: 13pt;}}@media only screen and (max-width: 479px){.TlfmSc{font-size: 15pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.TlfmSc{font-size: 17pt;}}@media only screen and (max-width: 479px){.PsKE7e{font-size: 11pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.PsKE7e{font-size: 11pt;}}@media only screen and (max-width: 479px){.TMjjoe{font-size: 9pt;}}@media only screen and (min-width: 480px) and (max-width: 767px){.TMjjoe{font-size: 9pt;}}</style><script nonce="t5QT6j54aipWTe2EOTmKFA">_at_config = [null,"AIzaSyChg3MFqzdi1P5J-YvEyakkSA1yU7HRcDI","897606708560-a63d8ia0t9dhtpdt4i3djab2m42see7o.apps.googleusercontent.com",null,null,null,null,null,null,null,null,null,null,null,"SITES_%s",null,null,null,null,null,null,null,null,null,["AHKXmL151TW6nB8W08LOqdRjAz5UDON_hdDAANAc8YGhWf5FeeQzcHK1PEZsqAM-V4ctXHRvW-uc",1,"CMaK9ajjsZgDFV3-SgAdQacENg",1796113264624965,[5703839,5704621,5706832,5706836,5738513,5738529,5743108,5743124,5776501,5776517,14101306,14101502,14101510,14101534,49472063,49472071,49644015,49644023,49769337,49769345,49822921,49822929,49833462,49833470,49842855,49842863,49924706,49924714,50223641,50223649,50266222,50266230,50273528,50273536,50297076,50297084,50586962,50586970,71079938,71079946,71085241,71085249,71120968,71120976,71376046,71376054,71387889,71387897,71465947,71465955,71528597,71528605,71530083,71530091,71544834,71544842,71546425,71546433,71658040,71658048,71659813,71659821,71689860,71689868,71710040,71710048,71798420,71798436,71825383,71825391,71855010,71855018,71897827,71897835,71960540,71960548,94327671,94327679,94353368,94353376,94386871,94386879,94434257,94434265,94629757,94629765,94692298,94692306,94785229,94785237,94904089,94904097,94918952,94918960,94940194,95087186,95087194,95111985,95111993,95112873,95112881,95314802,95314810,99251983,99251991,99368792,99368800,99402331,99402339,99440853,99440861,99457807,99457815,101492731,101492739,101519280,101519288,101562406,101562414,101575031,101575039,101687117,101687125,101836971,101836979,101837416,101837424,101860667,101860675,101887674,101887682,101889043,101889051,101917185,101917193,101922739,101922880,101933491,101933499,102030642,102030650,102059541,102059549,102070930,102070938,102146687,102146695,102161447,102161455,102178402,102178410,102198282,102198290,102244489,102244497,102280628,102280636,102287284,102287292,102343380,102343388,102402679,102402687,102469860,102469868,102517339,102517344,102548521,102548529,102673375,102685384,102685389,102685929,102685934,102718396,102721209,102721214,102727402,102727407,102761474,102761479,102762315,102762323,102783509,102783517,102787563,102807790,102807798,102867835,102867843,102883758,102883766,102902848,102902856,102903660,102903668,102909750,102909755,102925819,102925827,102926523,102926531,102944189,102944194,102944268,102944273,102944503,102944508,102944582,102944587,102944680,102944685,102944785,102944790,102956685,102956693,102972669,102972677,102988272,102988277,102988402,102988407,102988695,102988700,102988929,102988934,103011418,103011426,103163044,103163052,103276092,103285966,103285974,103286273,103286281,103286444,103286452,103288306,103288314,103289103,103289108,103289273,103289278,103326407,103326415,103343830,103343838,104530130,104573899,104573907,104575332,104575337,104575491,104575496,104575691,104575696,104575894,104615595,104615603,104699504,104699512,104761751,104761759,104794443,104794451,104842348,104842353,104907811,104907819,104976617,104976625,104983169,104983177,105083748,105083756,105087788,105087796,105125317,105125325,105180894,105180902,105283687,105283695,105292835,105292843,105346285,105346293,105360418,105360426,105373824,105373832,105393811,105393819,105439171,105439179,115511323,115511328,115601129,115601137,115626439,115626447,115669258,115669266,115818444,115818449,115821407,115821415,115854768,115854776,115909741,115909749,115955819,115955824,116062700,116062708,116068898,116068906,116176809,116176817,116221334,116221342,116276461,116276469,116282976,116282981,116372477,116372485,116400336,116400344,116416034,116416042,116418147,116418155,116425642,116538516,116538524,116567571,116567576,116609471,116609479,116699509,116699517,116756943,116756951,116783822,116783827,116840681,116840686,116901222,116901230,116901303,116901311,116901695,116901703,116902106,116902114,116902146,116902154,116907270,116907278,116908636,116908644,116909050,116909058,116909411,116909419,116909964,116909972,116910125,116910133,116920064,116920072,116920556,116920564,116929413,116929421,116980487,116980495,116982110,116982118,116982191,116982199,116982753,116982761,117010933,117010941,117223999,117224007,117268957,117268965,117283949,117283954,117286791,117286799,117290330,117290338,117309374,117309382,117410074,117457958,117457966,117503217,117503225,117504383,117504391,117547661,117547669,117668252,117668260,117895900,117895908,118094558,118094563,118098249,118098257,118110574,118110582,118171121,118237135,118237143,118281144,118281152,118285275,118291756,118291764,118367937,118367945,118368676,118368684,118417364,118417372,118484679,118484687,118787883,118787891,118961008,118961016,119022332,119022340,119096461,119096469,119109774,119109782,119208439,119208447,119209377,119346325,119367357,119367362,119528382,119528390,119566028,119566036,119595147,119595155,119605190,119605198,119667272,119667280,119671790,119671798,119771791,119771799,119870000,119870008,120049151,120049159,120050660,120050668,120175627,120175635,120305442,120305450,120493132,120493140,120619846,120619851,120650583,120650591,120730671,120730676,120735852,120735857,120773177,120773182,120797077,120797085,120812978,120900452,120900460,120982382,120982390,121064904,121064909,121110331,121110336,121123431,121123436,121172911,121191812,121191820,121286207,121286215,121346120,121346125,121372721,121377918,121377926,121381303,121381308,121381960,121383007,121406244,121406252,121431603,121431611,121442235,121442240,123364527,123364613,123364618,123399756,123399764,123433002,123433018,123690974,123690990,123769303,123769311,123948585,123948593,123948921,123948929,123949091,123949099,123949341,123949349,123949671,123949679,124018937,124018945,124129180,124129248]],null,null,null,null,0,null,null,null,null,null,null,null,null,null,"https://drive.google.com",null,null,null,null,null,null,null,null,null,0,1,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,"v2internal","https://docs.google.com",null,null,null,null,null,null,"https://sites.google.com/new/",null,null,null,null,null,0,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,1,"",null,null,null,null,null,null,null,null,null,null,null,null,6,null,null,"https://accounts.google.com/o/oauth2/auth","https://accounts.google.com/o/oauth2/postmessageRelay",null,null,null,null,78,"https://sites.google.com/new/?usp\u003dviewer_footer",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,"https://www.gstatic.com/atari/embeds/bbbac824948cd11ec13ee1bf92d30354/intermediate-frame-minified.html",0,null,"v2beta",null,null,null,null,null,null,null,"https://accounts.google.com/o/oauth2/iframe",null,null,null,null,null,null,"https://284414762-atari-embeds.googleusercontent.com/embeds/928209f300890cc864ba5f6dbbfbf517/inner-frame-minified.html",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,0,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,"https://sites.google.com/view/priyanshu-music-web-player/full-page-embed",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,0,null,null,null,null,null,null,0,null,"",null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,null,1,null,null,null,null,0,"[]",null,null,null,null,null,null,null,null,null,null,null,null,null,null,1,null,null,[1796113264632,"editors.sites-viewer-frontend_20261118.02_p0","1024486228",null,1,1,""],null,null,null,null,0,null,null,0,null,null,null,null,null,null,null,null,null,null,"https://domains.google.com",null,0,null,null,null,null,null,null,null,null,null,null,null,0,null,null,null,null,null,null,null,null,null,null,null,0,null,0,0,0,0,null,null,null,null,null,"https://www.google.com/calendar/embed",null,null,null,null,0,null,null,1,0,null,null,0,null,null,null,0,null,0,null,null,null,null,null,1,null,null,null,null,0,"PROD",null,null,null,0,null,null,0,"wYCZkqoz10fBWirfAym0S1sADKbJ",1,1,0,null,0,0,0,0,0,0,null,1,null,null,null,null,null,0,0,0,0,0,0]; window.globals = {"enableAnalytics":true,"webPropertyId":"","showDebug":false,"hashedSiteId":"4da853af86982a82d1e4e02bc16533203b0611176cef442f55df7812634ebbcd","normalizedPath":"view/priyanshu-music-web-player/full-page-embed","pageTitle":"Full Page Embed"}; function gapiLoaded() {if (globals.gapiLoaded == undefined) {globals.gapiLoaded = true;} else {globals.gapiLoaded();}}window.messages = []; window.addEventListener && window.addEventListener('message', function(e) {if (window.messages && e.data && e.data.magic == 'SHIC') {window.messages.push(e);}});</script><script src="https://apis.google.com/js/client.js?onload=gapiLoaded" nonce="t5QT6j54aipWTe2EOTmKFA"></script><script nonce="t5QT6j54aipWTe2EOTmKFA">(function(){var l=typeof Object.create=="function"?Object.create:function(a){var b=function(){};b.prototype=a;return new b},p=typeof Object.defineProperties=="function"?Object.defineProperty:function(a,b,c){if(a==Array.prototype||a==Object.prototype)return a;a[b]=c.value;return a},aa=function(a){a=["object"==typeof globalThis&&globalThis,a,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var b=0;b<a.length;++b){var c=a[b];if(c&&c.Math==Math)return c}throw Error("Cannot find global object");
},ba=aa(this),q=function(a,b){if(b)a:{var c=ba;a=a.split(".");for(var d=0;d<a.length-1;d++){var e=a[d];if(!(e in c))break a;c=c[e]}a=a[a.length-1];d=c[a];b=b(d);b!=d&&b!=null&&p(c,a,{configurable:!0,writable:!0,value:b})}},ca;if(typeof Object.setPrototypeOf=="function")ca=Object.setPrototypeOf;else{var da;a:{var ea={a:!0},fa={};try{fa.__proto__=ea;da=fa.a;break a}catch(a){}da=!1}ca=da?function(a,b){a.__proto__=b;if(a.__proto__!==b)throw new TypeError(a+" is not extensible");return a}:null}
var ha=ca,ia=function(a){var b=0;return function(){return b<a.length?{done:!1,value:a[b++]}:{done:!0}}},r=function(a){var b=typeof Symbol!="undefined"&&Symbol.iterator&&a[Symbol.iterator];if(b)return b.call(a);if(typeof a.length=="number")return{next:ia(a)};throw Error(String(a)+" is not an iterable or ArrayLike");},t=function(a){if(!(a instanceof Array)){a=r(a);for(var b,c=[];!(b=a.next()).done;)c.push(b.value);a=c}return a},ja=function(a){return u(a,a)},u=function(a,b){a.raw=b;Object.freeze&&(Object.freeze(a),
Object.freeze(b));return a},v=function(a,b){var c;b&&!b.done&&(c=a["return"])&&c.call(a)},w=function(a,b){return Object.prototype.hasOwnProperty.call(a,b)},ka=typeof Object.assign=="function"?Object.assign:function(a,b){if(a==null)throw new TypeError("No nullish arg");a=Object(a);for(var c=1;c<arguments.length;c++){var d=arguments[c];if(d)for(var e in d)w(d,e)&&(a[e]=d[e])}return a},la=function(){for(var a=Number(this),b=[],c=a;c<arguments.length;c++)b[c-a]=arguments[c];return b};
q("globalThis",function(a){return a||ba});q("Symbol",function(a){if(a)return a;var b=function(h,m){this.X=h;p(this,"description",{configurable:!0,writable:!0,value:m})};b.prototype.toString=function(){return this.X};var c="jscomp_symbol_"+(Math.random()*1E9>>>0)+"_",d=0,e=function(h){if(this instanceof e)throw new TypeError("Symbol is not a constructor");return new b(c+(h||"")+"_"+d++,h)};return e});
q("Symbol.iterator",function(a){if(a)return a;a=Symbol("Symbol.iterator");p(Array.prototype,a,{configurable:!0,writable:!0,value:function(){return ma(ia(this))}});return a});q("Symbol.toStringTag",function(a){return a?a:Symbol("Symbol.toStringTag")});var ma=function(a){var b=(typeof Iterator!="undefined"&&Iterator.prototype&&!Iterator.prototype.next?Iterator.prototype:null)||Object.prototype,c=l(b);c.next=a;b[Symbol.iterator]||(c[Symbol.iterator]=function(){return this});return c};
q("Symbol.dispose",function(a){return a?a:Symbol("Symbol.dispose")});
q("Iterator",function(a){var b=Object.getPrototypeOf,c=typeof Symbol!="undefined"&&Symbol.iterator&&[][Symbol.iterator]?[][Symbol.iterator]():null;b=(c=c&&b?b(c):null)&&b?b(c):null;b===Object.prototype&&(b=null);if(a&&b&&a.prototype===b)return a;var d=function(){if(!(this instanceof d)||this.constructor===d)throw new TypeError("Abstract Iterator not directly constructable");};b&&(d.prototype=b);p(d.prototype,"constructor",{configurable:!0,writable:!0,value:d});d.prototype[Symbol.iterator]||(d.prototype[Symbol.iterator]=
function(){return this});return d});
var x=function(a){if(Object(a)!==a)throw new TypeError("Expected an object");return a},na=function(a){try{var b=a["return"];typeof b=="function"&&b.call(a)}catch(c){}},oa=function(a,b){b==null&&(b=!0);return{value:a,done:b}},pa=null,qa=function(a,b){var c=pa;if(!c){var d=function(e,h){if(!e||e.ia!==e)throw new TypeError("Method called on incompatible object");var m=e.B;if(m===3)throw new TypeError("Generator is already running");if(m!=4){e.B=h&&m==1?4:3;try{if(h){var f=e.V,g=f["return"];if(g!=null){if(typeof g!=
"function")throw new TypeError("Iterator return is not a function");x(g.call(f))}}else{var k=e.W();if(k)return e.B=2,k}}finally{e.B!=2&&(e.B=4,e.W=e.V=null)}}return oa()};c=pa=l(Iterator.prototype);c.next=function(){return d(this,!1)};c.return=function(){return d(this,!0)};c[Symbol.toStringTag]="Iterator Helper"}c=l(c);c.ia=c;c.B=1;c.V=a;c.W=b;return c},ra=function(a,b){x(a);if(typeof b!="function")throw na(a),new TypeError("callback must be a function");},sa=function(a,b,c){ra(a,b);b=a.next;for(var d=
0,e;!(e=x(b.call(a))).done;){try{var h=c(e.value,d++)}catch(m){try{v(a,e)}catch(f){}throw m;}if(h){c=a["return"];c!=null&&x(c.call(a));break}}};q("Iterator.prototype.forEach",function(a){return a||function(b){sa(this,b,function(c,d){b(c,d)})}});var ta=function(a,b,c){ra(a,b);var d=a.next,e=0;return qa(a,function(){for(;;){var h=x(d.call(a));if(h.done)break;h=h.value;try{var m=b(h,e++)}catch(f){throw na(a),f;}if(!c||m)return oa(c?h:m,!1)}})};
q("Iterator.prototype.map",function(a){return a||function(b){return ta(this,b,!1)}});var ua=function(a,b){a instanceof String&&(a+="");var c=0,d=!1;return ma(function(){if(!d&&c<a.length){var e=c++;return{value:b(e,a[e]),done:!1}}d=!0;return{done:!0,value:void 0}})};q("Array.prototype.keys",function(a){return a?a:function(){return ua(this,function(b){return b})}});
q("WeakMap",function(a){function b(){}function c(g){var k=typeof g;return k==="object"&&g!==null||k==="function"}function d(g){if(!w(g,h)){var k=new b;p(g,h,{value:k})}}function e(g){var k=Object[g];k&&(Object[g]=function(n){if(n instanceof b)return n;Object.isExtensible(n)&&d(n);return k(n)})}if(function(){if(!a||!Object.seal)return!1;try{var g=Object.seal({}),k=Object.seal({}),n=new a([[g,2],[k,3]]);if(n.get(g)!=2||n.get(k)!=3)return!1;n.delete(g);n.set(k,4);return!n.has(g)&&n.get(k)==4}catch(I){return!1}}())return a;
var h="$jscomp_hidden_"+Math.random();e("freeze");e("preventExtensions");e("seal");var m=0,f=function(g){this.v=(m+=Math.random()+1).toString();if(g){g=r(g);for(var k;!(k=g.next()).done;)k=k.value,this.set(k[0],k[1])}};f.prototype.set=function(g,k){if(!c(g))throw Error("Invalid WeakMap key");d(g);if(!w(g,h))throw Error("WeakMap key fail: "+g);g[h][this.v]=k;return this};f.prototype.get=function(g){return c(g)&&w(g,h)?g[h][this.v]:void 0};f.prototype.has=function(g){return c(g)&&w(g,h)&&w(g[h],this.v)};
f.prototype.delete=function(g){return c(g)&&w(g,h)&&w(g[h],this.v)?delete g[h][this.v]:!1};return f});
q("Map",function(a){if(function(){if(!a||typeof a!="function"||!a.prototype.entries||typeof Object.seal!="function")return!1;try{var f=Object.seal({x:4}),g=new a(r([[f,"s"]]));if(g.get(f)!="s"||g.size!=1||g.get({x:4})||g.set({x:4},"t")!=g||g.size!=2)return!1;var k=g.entries(),n=k.next();if(n.done||n.value[0]!=f||n.value[1]!="s")return!1;n=k.next();return!(n.done||n.value[0].x!=4||n.value[1]!="t"||!k.next().done)}catch(I){return!1}}())return a;var b=new WeakMap,c=function(f){this[0]={};this[1]=h();
this.size=0;if(f){f=r(f);for(var g;!(g=f.next()).done;)g=g.value,this.set(g[0],g[1])}};c.prototype.set=function(f,g){f=f===0?0:f;var k=d(this,f);k.list||(k.list=this[0][k.id]=[]);k.entry?k.entry.value=g:(k.entry={next:this[1],l:this[1].l,head:this[1],key:f,value:g},k.list.push(k.entry),this[1].l.next=k.entry,this[1].l=k.entry,this.size++);return this};c.prototype.delete=function(f){f=d(this,f);return f.entry&&f.list?(f.list.splice(f.index,1),f.list.length||delete this[0][f.id],f.entry.l.next=f.entry.next,
f.entry.next.l=f.entry.l,f.entry.head=null,this.size--,!0):!1};c.prototype.clear=function(){this[0]={};this[1]=this[1].l=h();this.size=0};c.prototype.has=function(f){return!!d(this,f).entry};c.prototype.get=function(f){return(f=d(this,f).entry)&&f.value};c.prototype.entries=function(){return e(this,function(f){return[f.key,f.value]})};c.prototype.keys=function(){return e(this,function(f){return f.key})};c.prototype.values=function(){return e(this,function(f){return f.value})};c.prototype.forEach=
function(f,g){for(var k=this.entries(),n;!(n=k.next()).done;)n=n.value,f.call(g,n[1],n[0],this)};c.prototype[Symbol.iterator]=c.prototype.entries;var d=function(f,g){var k=g&&typeof g;k=="object"||k=="function"?b.has(g)?k=b.get(g):(k=""+ ++m,b.set(g,k)):k="p_"+g;var n=f[0][k];if(n&&w(f[0],k))for(f=0;f<n.length;f++){var I=n[f];if(g!==g&&I.key!==I.key||g===I.key)return{id:k,list:n,index:f,entry:I}}return{id:k,list:n,index:-1,entry:void 0}},e=function(f,g){var k=f[1];return ma(function(){if(k){for(;k.head!=
f[1];)k=k.l;for(;k.next!=k.head;)return k=k.next,{done:!1,value:g(k)};k=null}return{done:!0,value:void 0}})},h=function(){var f={};return f.l=f.next=f.head=f},m=0;return c});
q("Set",function(a){if(function(){if(!a||typeof a!="function"||!a.prototype.entries||typeof Object.seal!="function")return!1;try{var c=Object.seal({x:4}),d=new a(r([c]));if(!d.has(c)||d.size!=1||d.add(c)!=d||d.size!=1||d.add({x:4})!=d||d.size!=2)return!1;var e=d.entries(),h=e.next();if(h.done||h.value[0]!=c||h.value[1]!=c)return!1;h=e.next();return h.done||h.value[0]==c||h.value[0].x!=4||h.value[1]!=h.value[0]?!1:e.next().done}catch(m){return!1}}())return a;var b=function(c){this.j=new Map;if(c){c=
r(c);for(var d;!(d=c.next()).done;)this.add(d.value)}this.size=this.j.size};b.prototype.add=function(c){c=c===0?0:c;this.j.set(c,c);this.size=this.j.size;return this};b.prototype.delete=function(c){c=this.j.delete(c);this.size=this.j.size;return c};b.prototype.clear=function(){this.j.clear();this.size=0};b.prototype.has=function(c){return this.j.has(c)};b.prototype.entries=function(){return this.j.entries()};b.prototype.values=function(){return this.j.values()};b.prototype.keys=b.prototype.values;
b.prototype[Symbol.iterator]=b.prototype.values;b.prototype.forEach=function(c,d){var e=this;this.j.forEach(function(h){return c.call(d,h,h,e)})};return b});q("Array.prototype.entries",function(a){return a?a:function(){return ua(this,function(b,c){return[b,c]})}});q("Object.entries",function(a){return a?a:function(b){var c=[],d;for(d in b)w(b,d)&&c.push([d,b[d]]);return c}});q("Iterator.prototype.filter",function(a){return a||function(b){return ta(this,b,!0)}});
q("Array.from",function(a){return a?a:function(b,c,d){c=c!=null?c:function(f){return f};var e=[],h=typeof Symbol!="undefined"&&Symbol.iterator&&b[Symbol.iterator];if(typeof h=="function"){b=h.call(b);for(var m=0;!(h=b.next()).done;)e.push(c.call(d,h.value,m++))}else for(h=b.length,m=0;m<h;m++)e.push(c.call(d,b[m],m));return e}});q("Number.isFinite",function(a){return a?a:function(b){return typeof b!=="number"?!1:!isNaN(b)&&b!==Infinity&&b!==-Infinity}});
q("String.prototype.startsWith",function(a){return a?a:function(b,c){if(this==null)throw new TypeError("The 'this' value for String.prototype.startsWith must not be null or undefined");if(b instanceof RegExp)throw new TypeError("First argument to String.prototype.startsWith must not be a regular expression");var d=this+"";b+="";var e=d.length,h=b.length;c=Math.max(0,Math.min(c|0,d.length));for(var m=0;m<h&&c<e;)if(d[c++]!=b[m++])return!1;return m>=h}});
q("Object.hasOwn",function(a){return a?a:function(b,c){return Object.prototype.hasOwnProperty.call(b,c)}});q("Object.values",function(a){return a?a:function(b){var c=[],d;for(d in b)w(b,d)&&c.push(b[d]);return c}});q("Math.log2",function(a){return a?a:function(b){return Math.log(b)/Math.LN2}});q("Array.prototype.values",function(a){return a?a:function(){return ua(this,function(b,c){return c})}});/*

 Copyright The Closure Library Authors.
 SPDX-License-Identifier: Apache-2.0
*/
var y=this||self,va=function(a){var b=typeof a;return b!="object"?b:a?Array.isArray(a)?"array":b:"null"},wa=function(a,b){function c(){}c.prototype=b.prototype;a.ja=b.prototype;a.prototype=new c;a.prototype.constructor=a;a.nb=function(d,e,h){for(var m=Array(arguments.length-2),f=2;f<arguments.length;f++)m[f-2]=arguments[f];return b.prototype[e].apply(d,m)}};/*

 Copyright Google LLC
 SPDX-License-Identifier: Apache-2.0
*/
var xa="src srcdoc codebase data href rel action formaction sandbox icon".split(" ");var ya={};function za(){if(ya!==ya)throw Error("Bad secret");};var Aa=function(a){za();this.ga=a};Aa.prototype.toString=function(){return this.ga};var Ba=ja([""]),Ca=u(["\x00"],["\\0"]),Da=u(["\n"],["\\n"]),Ea=u(["\x00"],["\\u0000"]),Fa=ja([""]),Ga=u(["\x00"],["\\0"]),Ha=u(["\n"],["\\n"]),Ia=u(["\x00"],["\\u0000"]);function z(a){return Object.isFrozen(a)&&Object.isFrozen(a.raw)}function A(a){return a.toString().indexOf("`")===-1}var Ja=A(function(a){return a(Ba)})||A(function(a){return a(Ca)})||A(function(a){return a(Da)})||A(function(a){return a(Ea)}),Ka=z(Fa)&&z(Ga)&&z(Ha)&&z(Ia);var La=function(a){za();this.ha=a};La.prototype.toString=function(){return this.ha};new La("about:blank");new La("about:invalid#zClosurez");var Ma=[],Na=function(a){console.warn("A URL with content '"+a+"' was sanitized away.")};Ma.indexOf(Na)===-1&&Ma.push(Na);var Oa=ja(["mica-"]);
(function(a){if(!Array.isArray(a)||!Array.isArray(a.raw)||a.length!==a.raw.length||!Ja&&a===a.raw||!(Ja&&!Ka||z(a))||1!==a.length)throw new TypeError("\n    ############################## ERROR ##############################\n\n    It looks like you are trying to call a template tag function (fn`...`)\n    using the normal function syntax (fn(...)), which is not supported.\n\n    The functions in the safevalues library are not designed to be called\n    like normal functions, and doing so invalidates the security guarantees\n    that safevalues provides.\n\n    If you are stuck and not sure how to proceed, please reach out to us\n    instead through:\n     - go/ise-hardening-yaqs (preferred) // LINE-INTERNAL\n     - g/ise-hardening // LINE-INTERNAL\n     - https://github.com/google/safevalues/issues\n\n    ############################## ERROR ##############################");var b=
a[0].toLowerCase();if(b.indexOf("on")===0||"on".indexOf(b)===0)throw Error("Prefix '"+a[0]+"' does not guarantee the attribute to be safe as it is also a prefix for event handler attributesPlease use 'addEventListener' to set event handlers.");xa.forEach(function(c){if(c.indexOf(b)===0)throw Error("Prefix '"+a[0]+"' does not guarantee the attribute to be safe as it is also a prefix for the security sensitive attribute '"+(c+"'. Please use native or safe DOM APIs to set the attribute."));});return new Aa(b)})(Oa);function B(a,b){if(Error.captureStackTrace)Error.captureStackTrace(this,B);else{var c=Error().stack;c&&(this.stack=c)}a&&(this.message=String(a));b!==void 0&&(this.cause=b)}wa(B,Error);B.prototype.name="CustomError";function C(a,b){a=a.split("%s");for(var c="",d=a.length-1,e=0;e<d;e++)c+=a[e]+(e<b.length?b[e]:"%s");B.call(this,c+a[d])}wa(C,B);C.prototype.name="AssertionError";function D(a,b,c,d){var e="Assertion failed";if(c){e+=": "+c;var h=d}else a&&(e+=": "+a,h=b);throw new C(""+e,h||[]);}
var E=function(a,b,c){a||D("",null,b,Array.prototype.slice.call(arguments,2));return a},Pa=function(a,b,c){a==null&&D("Expected to exist: %s.",[a],b,Array.prototype.slice.call(arguments,2));return a},Qa=function(a,b){throw new C("Failure"+(a?": "+a:""),Array.prototype.slice.call(arguments,1));},Ra=function(a,b,c){typeof a!=="string"&&D("Expected string but got %s: %s.",[va(a),a],b,Array.prototype.slice.call(arguments,2))},Sa=function(a,b,c){Array.isArray(a)||D("Expected array but got %s: %s.",[va(a),
a],b,Array.prototype.slice.call(arguments,2));return a};var Ta;function Ua(a){var b;((b=Ta)!=null?b:Ta=[]).push(a)};var F=function(a,b,c,d){d=d===void 0?!1:d;E(a,"Invalid service id + "+a);c=c||[];for(var e=0;e<c.length;e++)E(c[e],"Invalid dependency "+c[e]+" (index in dependency array: "+e+") for service "+a);this.N=a;this.m=b||null;this.F=[];Va(this,c,d);this.R=!1};F.prototype.toString=function(){return this.N};
var Va=function(a,b,c){c=c===void 0?!1:c;E(!a.R,"Error while adding dependencies. The dependencies cannot be changed after they were read.");a.F=a.F.concat(b);if(c){if(!a.m)throw Error("A module ID must be set on the Fava ServiceId "+a.N+" in order to modify extra edges.");b.map(function(d){return d.m}).filter(Boolean).forEach(function(d){Ua(function(e){e.Y(E(a.m),d)})})}},Xa=function(){var a=G.o,b=[G.D],c=Wa;c=c===void 0?!1:c;E(!a.R,"Error while removing dependencies. The dependencies cannot be changed after they were read.");
if(c){if(!a.m)throw Error("A module ID must be set on the Fava ServiceId "+a.N+" in order to modify extra edges.");b.map(function(d){return d.m}).filter(Boolean).forEach(function(d){Ua(function(e){e.Ab(E(a.m),d)})})}a.F=a.F.filter(function(d){return b.indexOf(d)===-1})};new F("n73qwf","n73qwf");new F("MpJwZc","MpJwZc");function H(){this.G=this.G;this.H=this.H}H.prototype.G=!1;H.prototype.dispose=function(){this.G||(this.G=!0,this.da())};H.prototype[Symbol.dispose]=function(){this.dispose()};H.prototype.da=function(){if(this.H)for(;this.H.length;)this.H.shift()()};function Ya(a){var b=Za,c;for(c in b)a.call(void 0,b[c],c,b)};function J(a,b){b=b===void 0?new Set:b;if(b.has(a))return"(Recursive reference)";switch(typeof a){case "object":if(a){var c=Object.getPrototypeOf(a);switch(c){case Map.prototype:case Set.prototype:case Array.prototype:b.add(a);var d="["+Array.from(a,function(e){return J(e,b)}).join(", ")+"]";b.delete(a);c!==Array.prototype&&(d=$a(c.constructor)+"("+d+")");return d;case Object.prototype:return b.add(a),c="{"+Object.entries(a).map(function(e){var h=r(e);e=h.next().value;h=h.next().value;return e+": "+
J(h,b)}).join(", ")+"}",b.delete(a),c;default:return d="Object",c&&c.constructor&&(d=$a(c.constructor)),typeof a.toString==="function"&&a.toString!==Object.prototype.toString?d+"("+String(a)+")":"(object "+d+")"}}break;case "function":return"function "+$a(a);case "number":if(!Number.isFinite(a))return String(a);break;case "bigint":return a.toString(10)+"n";case "symbol":return a.toString()}return JSON.stringify(a)}
function $a(a){var b=a.displayName;return b&&typeof b==="string"||(b=a.name)&&typeof b==="string"?b:(a=/function\s+([^\(]+)/m.exec(String(a)))?a[1]:"(Anonymous)"};function ab(a,b){var c=bb,d=[];cb(b,a,d)||db.apply(null,[void 0,c,"Guard "+b.S().trim()+" failed:"].concat(t(d.reverse())))}function K(a,b){var c=bb;a||db("Guard truthy failed:",b||c||"Expected truthy, got "+J(a))}function eb(a,b){a.yb=!0;a.S=typeof b==="function"?b:function(){return b};return a}function cb(a,b,c){var d=a(b,c);d||fb(c,function(){var e="";e.length>0&&(e+=": ");return e+"Expected "+a.S().trim()+", got "+J(b)});return d}
function fb(a,b){a==null||a.push((typeof b==="function"?b():b).trim())}var bb=void 0;function gb(a){return typeof a==="function"?a():a}function db(){throw Error(la.apply(0,arguments).map(gb).filter(Boolean).join("\n").trim().replace(/:$/,""));};var hb=eb(function(a){return typeof a==="boolean"},"boolean");function ib(){var a=jb;return eb(function(b){return b===a},function(){return J(a)})};var jb=Symbol(),L=function(){var a=jb;this.L=new Map([[kb,!0]]);ab(a,ib())};L.prototype.get=function(a){return this.L.get(a)};L.prototype.has=function(a){return this.L.has(a)};L.prototype.keys=function(a){ab(a,ib());return this.L.keys()};var lb=function(){this.T=hb};lb.prototype.check=function(a){this.T!=null&&ab(a,this.T)};var kb=new lb,mb=new Set;function nb(){return["No root trace was ever created in this execution context; There are ",mb.size," other active traces."]}var ob=globalThis;Object.hasOwn(ob,"traceContext")||Object.defineProperty(ob,"traceContext",{get:nb});try{var pb,qb,rb=(qb=(pb=window)==null?void 0:pb.top)!=null?qb:y;rb.U3bHHf!=null||(rb.U3bHHf=0);rb.U3bHHf++}catch(a){y.U3bHHf!=null||(y.U3bHHf=0),y.U3bHHf++};var M=function(a,b){this.name=a;this.value=b};M.prototype.toString=function(){return this.name};var sb=new M("OFF",Infinity),tb=new M("WARNING",900),ub=new M("CONFIG",700),vb=function(){this.C=0;this.clear()},wb;vb.prototype.clear=function(){this.O=Array(this.C);this.P=-1;this.U=!1};var Ab=function(){this.reset(xb||sb,yb,zb,void 0,void 0)};Ab.prototype.reset=function(){};
var Bb=function(a,b){b=b===void 0?null:b;this.level=null;this.ea=[];this.parent=b||null;this.children=[];this.M={getName:function(){return a}}},Cb=function(a){if(a.level)return a.level;if(a.parent)return Cb(a.parent);Qa("Root logger has no level set.");return sb},Fb=function(){for(var a=Db,b=Eb;b;)b.ea.forEach(function(c){c(a)}),b=b.parent},Gb=function(){this.entries={};var a=new Bb("");a.level=ub;this.entries[""]=a},Hb,Ib=function(a,b){var c=a.entries[b];if(c)return c;c=Ib(a,b.slice(0,Math.max(b.lastIndexOf("."),
0)));var d=new Bb(b,c);a.entries[b]=d;c.children.push(d);return d},Jb=function(){Hb||(Hb=new Gb);return Hb},N=function(a){return Ib(Jb(),a).M};var Kb;if(y==null?0:(Kb=y.Symbol)==null?0:Kb.for){var Lb=Symbol.for("google.goem");y[Lb]||(y[Lb]=new WeakMap)};var O=new Set;K(!0,"Event name <wZVHld> may not contain ':' or ';'");if(O.has("wZVHld"))throw Error("Event <wZVHld> has already been declared.");O.add("wZVHld");K(!0,"Event name <nDa8ic> may not contain ':' or ';'");if(O.has("nDa8ic"))throw Error("Event <nDa8ic> has already been declared.");O.add("nDa8ic");K(!0,"Event name <o07HZc> may not contain ':' or ';'");if(O.has("o07HZc"))throw Error("Event <o07HZc> has already been declared.");O.add("o07HZc");K(!0,"Event name <UjQMac> may not contain ':' or ';'");
if(O.has("UjQMac"))throw Error("Event <UjQMac> has already been declared.");O.add("UjQMac");K(!0,"Event name <ti6hGc> may not contain ':' or ';'");if(O.has("ti6hGc"))throw Error("Event <ti6hGc> has already been declared.");O.add("ti6hGc");K(!0,"Event name <ZYIfFd> may not contain ':' or ';'");if(O.has("ZYIfFd"))throw Error("Event <ZYIfFd> has already been declared.");O.add("ZYIfFd");K(!0,"Event name <TGB85e> may not contain ':' or ';'");if(O.has("TGB85e"))throw Error("Event <TGB85e> has already been declared.");O.add("TGB85e");K(!0,"Event name <RXQi4b> may not contain ':' or ';'");
if(O.has("RXQi4b"))throw Error("Event <RXQi4b> has already been declared.");O.add("RXQi4b");K(!0,"Event name <sn54Q> may not contain ':' or ';'");if(O.has("sn54Q"))throw Error("Event <sn54Q> has already been declared.");O.add("sn54Q");K(!0,"Event name <eQsQB> may not contain ':' or ';'");if(O.has("eQsQB"))throw Error("Event <eQsQB> has already been declared.");O.add("eQsQB");K(!0,"Event name <CGLD0d> may not contain ':' or ';'");
if(O.has("CGLD0d"))throw Error("Event <CGLD0d> has already been declared.");O.add("CGLD0d");K(!0,"Event name <ZpywWb> may not contain ':' or ';'");if(O.has("ZpywWb"))throw Error("Event <ZpywWb> has already been declared.");O.add("ZpywWb");K(!0,"Event name <O1htCb> may not contain ':' or ';'");if(O.has("O1htCb"))throw Error("Event <O1htCb> has already been declared.");O.add("O1htCb");K(!0,"Event name <k9KYye> may not contain ':' or ';'");
if(O.has("k9KYye"))throw Error("Event <k9KYye> has already been declared.");O.add("k9KYye");K(!0,"Event name <g6cJHd> may not contain ':' or ';'");if(O.has("g6cJHd"))throw Error("Event <g6cJHd> has already been declared.");O.add("g6cJHd");K(!0,"Event name <otb29e> may not contain ':' or ';'");if(O.has("otb29e"))throw Error("Event <otb29e> has already been declared.");O.add("otb29e");K(!0,"Event name <FNFY6c> may not contain ':' or ';'");
if(O.has("FNFY6c"))throw Error("Event <FNFY6c> has already been declared.");O.add("FNFY6c");K(!0,"Event name <TvD9Pc> may not contain ':' or ';'");if(O.has("TvD9Pc"))throw Error("Event <TvD9Pc> has already been declared.");O.add("TvD9Pc");K(!0,"Event name <AHmuwe> may not contain ':' or ';'");if(O.has("AHmuwe"))throw Error("Event <AHmuwe> has already been declared.");O.add("AHmuwe");K(!0,"Event name <O22p3e> may not contain ':' or ';'");
if(O.has("O22p3e"))throw Error("Event <O22p3e> has already been declared.");O.add("O22p3e");K(!0,"Event name <JIbuQc> may not contain ':' or ';'");if(O.has("JIbuQc"))throw Error("Event <JIbuQc> has already been declared.");O.add("JIbuQc");K(!0,"Event name <ih4XEb> may not contain ':' or ';'");if(O.has("ih4XEb"))throw Error("Event <ih4XEb> has already been declared.");O.add("ih4XEb");K(!0,"Event name <sPvj8e> may not contain ':' or ';'");
if(O.has("sPvj8e"))throw Error("Event <sPvj8e> has already been declared.");O.add("sPvj8e");K(!0,"Event name <GvneHb> may not contain ':' or ';'");if(O.has("GvneHb"))throw Error("Event <GvneHb> has already been declared.");O.add("GvneHb");K(!0,"Event name <rcuQ6b> may not contain ':' or ';'");if(O.has("rcuQ6b"))throw Error("Event <rcuQ6b> has already been declared.");O.add("rcuQ6b");K(!0,"Event name <dyRcpb> may not contain ':' or ';'");
if(O.has("dyRcpb"))throw Error("Event <dyRcpb> has already been declared.");O.add("dyRcpb");K(!0,"Event name <u0pjoe> may not contain ':' or ';'");if(O.has("u0pjoe"))throw Error("Event <u0pjoe> has already been declared.");O.add("u0pjoe");"#".replace(/([-()\[\]{}+?*.$\^|,:#<!\\])/g,"\\$1").replace(/\x08/g,"\\x08");/*

 Copyright 2024 Google, Inc
 SPDX-License-Identifier: MIT
*/
Object.create(null);var Mb=[];var P=function(){this.K={}};P.prototype.register=function(a,b){K(a,"registerInterface() or atInterface() was called with a ServiceId that doesn't exist. The first parameter to this function must exactly match the class name which was passed to goog.module / goog.provide, but in ALL_CAPS and without the suffix. \nFor example, goog.module('ns.FooBarInterface') creates FOO_BAR as its ServiceId.\nSee http://go/wiz-ids");K(!this.K[a.toString()],"<"+a+"> is already registered.");this.K[a.toString()]=b};
var Ob=function(a){var b=Nb().K[a.toString()];if(!b)throw K(b,"Could not find interface "+a+".Interface ServiceIds must exactly match the class name which was passed to goog.module / goog.provide, but with the Wiz.id suffix without the suffix.\nFor example, goog.module('ns.FooBarInterface') creates 'ns.FooBarInterfaceWiz.id' as its ServiceId.\nSee http://go/wiz-ids"),Error("Interface "+a+" cannot be retrieved.");return b},Nb=function(){E(!Object.isSealed(P),"Cannot use getInstance() with a sealed constructor.");
var a="J";if(P.J&&P.hasOwnProperty(a))a=P.J;else{Mb.push(P);var b=new P;P.J=b;E(P.hasOwnProperty(a),"Could not instantiate singleton.");a=b}return a};var Pb,Qb;a:{for(var Rb=["CLOSURE_FLAGS"],Sb=y,Tb=0;Tb<Rb.length;Tb++)if(Sb=Sb[Rb[Tb]],Sb==null){Qb=null;break a}Qb=Sb}var Ub=Qb&&Qb[513659523];Pb=Ub!=null?Ub:!0;var Vb=new Map,Wb=new Map,Xb=new Map,Yb=new Map;function Zb(a,b){b=$b(a,b);(a=b.m)&&ac(Yb,a,function(){return new Set}).add(b);return b}function ac(a,b,c){var d=a.get(b);d||(d=c(b),a.set(b,d));return d}function $b(a,b){var c=Xb.get(a);c||(c=b,Xb.set(a,c));return c};var bc=["jscontroller","jsmodel","jsowner"];function cc(a){a=a===void 0?"":a;return bc.map(function(b){return a+" ["+b+"]"}).join(",")+","+(a+' [jsaction*="trigger."]')}cc();["[jsname=coFSxe]","[mica-app-id]"].map(function(a){return cc(a)});(function(){try{if(typeof window.EventTarget==="function")return new EventTarget}catch(a){}try{return document.createElement("div")}catch(a){}return null})();var dc=RegExp("^(?:([^:/?#.]+):)?(?://(?:([^\\\\/?#]*)@)?([^\\\\/?#]*?)(?::([0-9]+))?(?=[\\\\/?#]|$))?([^?#]+)?(?:\\?([^#]*))?(?:#([\\s\\S]*))?$");function ec(a,b){if(a){a=a.split("&");for(var c=0;c<a.length;c++){var d=a[c].indexOf("="),e=null;if(d>=0){var h=a[c].substring(0,d);e=a[c].substring(d+1)}else h=a[c];b(h,e?decodeURIComponent(e.replace(/\+/g," ")):"")}}}
function fc(a,b,c){Ra(a);if(Array.isArray(b)){Sa(b);for(var d=0;d<b.length;d++)fc(a,String(b[d]),c)}else b!=null&&c.push(a+(b===""?"":"="+encodeURIComponent(String(b))))};var Q=function(){H.call(this)};Q.prototype=l(H.prototype);Q.prototype.constructor=Q;if(ha)ha(Q,H);else for(var R in H)if(R!="prototype")if(Object.defineProperties){var hc=Object.getOwnPropertyDescriptor(H,R);hc&&Object.defineProperty(Q,R,hc)}else Q[R]=H[R];Q.ja=H.prototype;Q.prototype.init=function(){};N("fava.debug.ErrorReporter");new Q;var ic=typeof Symbol==="function"&&typeof Symbol()==="symbol";function jc(a,b,c){return typeof Symbol==="function"&&typeof Symbol()==="symbol"?(c===void 0?0:c)&&Symbol.for&&a?Symbol.for(a):a!=null?Symbol(a):Symbol():b}var kc=jc("jas",void 0,!0),lc=jc("destroyedStructure","destroyedStructure");E(Math.round(Math.log2(Math.max.apply(Math,t(Object.values({Oa:1,Na:2,Ma:4,Va:8,hb:16,Ta:32,qa:64,Ga:128,Da:256,gb:512,Ea:1024,Ha:2048,Ua:4096,Pa:8192})))))===13);var mc=ic?Pa(kc):"xb",nc=Object.getOwnPropertyDescriptor(Array.prototype,"fa");Object.defineProperties(Array.prototype,{fa:{get:function(){var a=oc(this);return nc?nc.get.call(this)+"|"+a:a},configurable:!0,enumerable:!1}});
function oc(a){function b(e,h){e&c&&d.push(h)}var c=Sa(a,"state is only maintained on arrays.")[mc]|0,d=[];b(1,"IS_REPEATED_FIELD");b(2,"IS_IMMUTABLE_ARRAY");b(4,"IS_API_FORMATTED");b(512,"STRING_FORMATTED");b(1024,"GBIGINT_FORMATTED");b(1024,"BINARY");b(8,"ONLY_MUTABLE_VALUES");b(16,"UNFROZEN_SHARED");b(32,"MUTABLE_REFERENCES_ARE_OWNED");b(64,"CONSTRUCTED");b(128,"HAS_MESSAGE_ID");b(256,"FROZEN_ARRAY");b(2048,"HAS_WRAPPER");b(4096,"MUTABLE_SUBSTRUCTURES");b(8192,"KNOWN_MAP_ARRAY");c&64&&(E(c&64),
a=c>>14&1023||536870912,a!==536870912&&d.push("pivot: "+a));return d.join(",")};var pc=typeof Symbol!="undefined"&&typeof Symbol.hasInstance!="undefined";Object.freeze({});var qc=function(){throw Error("please construct maps as mutable then call toImmutable");};if(pc){var rc=function(){throw Error("Cannot perform instanceof checks on ImmutableMap: please use isImmutableMap or isMutableMap to assert on the mutability of a map. See go/jspb-api-gotchas#immutable-classes for more information");},sc={};Object.defineProperties(qc,(sc[Symbol.hasInstance]={value:rc,configurable:!1,writable:!1,enumerable:!1},sc));E(qc[Symbol.hasInstance]===rc,"defineProperties did not work: was it monkey-patched?")};typeof Proxy!=="undefined"&&new Proxy({},{getPrototypeOf:S,setPrototypeOf:S,isExtensible:S,preventExtensions:S,getOwnPropertyDescriptor:S,defineProperty:S,has:S,get:S,set:S,deleteProperty:S,apply:S,construct:S});function S(a,b){if(b===lc)return!0;throw Error("this array or object is owned by JSPB and should not be reused, did you mean to copy it with copyJspbArray? See go/jspb-api-gotchas#construct_from_array");};E(!0);new L;new L;Object.create(null);var tc=[].concat(t("click dblclick focus focusin blur error focusout keydown keyup keypress load mouseover mouseout mouseenter mouseleave mousemove submit toggle touchstart touchend touchmove touchcancel auxclick change compositionstart compositionupdate compositionend beforeinput input select selectstart textinput copy cut paste mousedown mouseup wheel contextmenu dragover dragenter dragleave drop dragstart dragend pointerdown pointermove pointerup pointercancel pointerenter pointerleave pointerover pointerout gotpointercapture lostpointercapture ended loadedmetadata pagehide pageshow visibilitychange beforematch".split(" ")),
["transitionend","animationend","animationstart"]);Object.freeze(tc);function uc(a){return ac(Vb,a.toString(),function(){return new Set})};uc("GmEyCb").add("qTnoBf");function vc(a,b,c,d){d=d===void 0?!1:d;b=new F(a,(b!=null?b:null)||void 0,c,d===void 0?!1:d);return Zb(a,b)};function wc(a){return vc(a,a,[])};var xc=new Set;function yc(a){if(xc.has(a.toString()))throw Error("ID "+a.toString()+" is already registered as a synchronous Wiz object.");xc.add(a.toString())};var T=wc("qTnoBf");yc(T);uc("GmEyCb").add("yGfSdd");var zc=wc("yGfSdd");yc(zc);var U=function(){this.i={};this.I="";this.A={}};U.prototype.toString=function(){var a=this.I+Ac(this);var b=this.A;var c=[],d;for(d in b)fc(d,b[d],c);b=c.join("&");c="";b!=""&&(c="?"+b);return a+c};
var Bc=function(a){a=V(a,"md");return!!a&&a!=="0"},Ac=function(a){var b=[];E(a.i.k!==void 0,"An SCS JS URL must have a row key.");var c=function(d){a.i[d]!==void 0&&b.push(d+"="+a.i[d])};Bc(a)?(c("md"),c("k"),c("ck"),c("am"),c("slk"),c("sm"),c("rs"),c("gssmodulesetproto"),c("dti"),c("dbwh")):(c("sdch"),c("k"),c("ck"),c("am"),c("amc"),c("slk"),c("rt"),"d"in a.i||(a.i.d="0"),c("d"),c("exm"),c("excm"),(a.i.excm||a.i.exm)&&b.push("ed=1"),c("im"),c("dg"),c("sm"),V(a,"br")!="1"&&V(a,"br")!="0"||c("br"),
c("br-d"),V(a,"rb")=="1"&&c("rb"),V(a,"zs")!=="0"&&c("zs"),Cc(a)!==""&&c("wt"),c("gssmodulesetproto"),c("ujg"),c("sp"),c("ichc"),c("rs"),c("cb"),c("ccb"),c("ee"),c("dti"),c("dbwh"),c("ic"),a.i.cb&&c("pc"),c("m"));return b.join("/")},V=function(a,b){return a.i[b]?a.i[b]:null};U.prototype.getQueryParameter=function(a){return this.A[a]};
var Cc=function(a){switch(V(a,"wt")){case "0":return"0";case "1":return"1";case "2":return"2";default:return""}},Dc=function(a){var b=V(a,"ee");if(!b)return new Map;a=new Map;b=r(b.split(";"));var c=b.next();try{for(;!c.done;c=b.next()){var d=r(c.value.split(":")),e=d.next().value,h=d.next().value,m=new Set;a.set(e,m);var f=r(h.split(",")),g=f.next();try{for(;!g.done;g=f.next())m.add(g.value)}finally{v(f,g)}}}finally{v(b,c)}return a};
U.prototype.clone=function(){var a=new U;a.i=ka({},this.i);a.I=this.I;a.A=ka({},this.A);return a};
var Gc=function(a){var b=b===void 0?!0:b;var c=Ec(a);E(Fc(c),"URL is not a valid SCS JS URL.");var d=new U,e=c.match(dc)[5];Ya(function(m){var f=e.match("/"+m+"=([^/]+)");f&&((f=f[1])?d.i[m]=f:delete d.i[m])});var h="";h=a.indexOf("_/ss/")!=-1?"_/ss/":"_/js/";d.I=a.substr(0,a.indexOf(h)+h.length);if(!b)return d;(a=c.match(dc)[6]||null)&&ec(a,function(m,f){d.A[m]=f});return d},Fc=function(a){a=(a=Ec(a).match(dc)[5]||null)?decodeURI(a):a;return a===null?!1:RegExp("(/_/js/)|(/_/ss/)","g").test(a)?/\/k=/.test(a):
!1},Ec=function(a){return a.startsWith("https://uberproxy-pen-redirect.corp.google.com/uberproxy/pen?url=")?a.substr(65):a},Za={Ya:"k",ra:"ck",Sa:"m",Ba:"exm",za:"excm",la:"am",ma:"amc",Qa:"mm",Xa:"rt",Ja:"d",Aa:"ed",fb:"sv",sa:"deob",na:"cb",pa:"ccb",oa:"cbi",bb:"rs",Za:"sdch",Ka:"im",ta:"dg",xa:"br",wa:"br-d",ya:"rb",lb:"zs",kb:"wt",Ca:"ee",eb:"sm",Ra:"md",Fa:"gssmodulesetproto",jb:"ujg",ib:"sp",Ia:"ichc",ab:"slk",va:"dti",ua:"dbwh",La:"ic",Wa:"pc"};function Hc(){var a=y._F_jsUrl?"":"base-js";a=a===void 0?"":a;var b="";var c=y._F_jsUrl;a:{if(typeof document!=="undefined"&&document&&document.getElementById&&(a=document.getElementById(a))){var d=a.tagName.toUpperCase();if(d=="SCRIPT"||d=="LINK")break a}a=null}a&&(b=a.src?a.src:a.getAttribute("href"));if(c&&b){if(c!=b)throw Error("Ambiguous base-js URL: found both _F_jsUrl "+c+" and base-js tag "+b);b=c}else b=c||b;if(!Fc(b))throw Error("Unable to determine JS module path parameters.");return b}
;var Ic=!1,Jc=!1;var Wa=!function(){if(Ic)return Jc;Ic=!0;try{var a=Hc()}catch(c){return!1}var b=Dc(Gc(a));if(b.size===0)return!1;Ua(function(c){var d=r(b.entries()),e=d.next();try{for(;!e.done;e=d.next()){var h=r(e.value),m=h.next().value,f=h.next().value,g=m,k=r(f),n=k.next();try{for(;!n.done;n=k.next())c.Y(g,n.value)}finally{v(k,n)}}}finally{v(d,e)}});return Jc=!0}();var Kc=[],Lc=function(a,b){if((new Set([].concat(t(a.Z),t(a.aa)))).has(b.toString()))return!0;a=new Set([].concat(t(a.ba),t(a.ca)));a=r(a);var c=a.next();try{for(;!c.done;c=a.next())if(Lc(Ob(c.value),b))return!0}finally{v(a,c)}return!1};var W=vc("GmEyCb","NJ1rfe",zc?[zc]:void 0,Wa&&!0);Nb().register(W,new function(a,b,c,d,e,h){var m=this;h=h===void 0?null:h;this.o=a;this.Z=b;this.aa=c;this.ba=d;this.ca=e;this.D=h;this.u=null;this.ka=!1;this.M=N("wiz.interface.Interface");Kc.push(this);this.toString=function(){var f,g,k=(g=(f=m.u)!=null?f:m.D)!=null?g:"no default implementation";return m.o+" <"+k+">"}}(W,uc(W),new Set,ac(Wb,W.toString(),function(){return new Set}),new Set,zc));yc(W);var G=Ob(W),Mc=Wa&&!0;
if(G.u!==T){if(G.u!==T){K(!G.u,"Failed to set the default implementation to <"+T+">: The default implementation of a wiz.atInterface may only be overridden once, and it was already overridden by <"+(G.u+">"));K(!G.ka,"The defaultImplementationId for <"+G.o+"> was already read. Make sure to only set it from your base module. It is currently set to <"+(G.D+">"));K(T instanceof F,"serviceId <"+T+"> should be a fava.services.ServiceId");if(xc.has(G.o.toString())){var Nc=xc.has(T.toString());K(Nc,"The default implementation ("+
T+") passed to setDefaultImplementationId is not a synchronous Wiz object and cannot be used with a synchronously instantiable interface ("+(G.o+")."))}if(!Lc(G,T)){var X=G.M,Oc="serviceId <"+T+"> doesn't implement <"+G.o+">";if(X){var Pc=Oc,Y=tb,Qc;if(Qc=X){var Rc;if(Rc=X&&Y){var Sc=Y.value,Tc;Tc=X?Cb(Ib(Jb(),X.getName())):sb;Rc=Sc>=Tc.value}Qc=Rc}if(Qc){Y=Y||sb;var Eb=Ib(Jb(),X.getName());typeof Pc==="function"&&(Pc=Pc());var Z;wb||(wb=new vb);Z=wb;var Db;var xb=Y,yb=Pc,zb=X.getName();if(Z.C>0){var Uc=
(Z.P+1)%Z.C;Z.P=Uc;if(Z.U){var Vc=Z.O[Uc];Vc.reset(xb,yb,zb);Db=Vc}else Z.U=Uc==Z.C-1,Db=Z.O[Uc]=new Ab}else Db=new Ab;Fb()}}}G.D&&Xa();G.u=T}Va(G.o,[T],Mc)};N("goog.net.XhrIo");N("goog.debug.ErrorReporter");N("fava.debug.DebugService");ka({},{attributes:{},handleError:function(a){throw a;}},{pb:!0,rb:!1,sb:Pb,tb:Pb,ub:!1,mb:!1,qb:!0,wb:!1,zb:!1,ob:!1});new F("a");}).call(this);
</script><script nonce="t5QT6j54aipWTe2EOTmKFA">const imageUrl =  null ;
      function bgImgLoaded() {
        if (!globals.headerBgImgLoaded) {
          globals.headerBgImgLoaded = new Date().getTime();
        } else {
          globals.headerBgImgLoaded();
        }
      }
      if (imageUrl) {
        const img = new Image();
        img.src = imageUrl;
        img.onload = bgImgLoaded;
        globals.headerBgImgExists = true;
      } else {
        globals.headerBgImgExists = false;
      }
      </script></head><body dir="ltr" class="" itemscope itemtype="http://schema.org/WebPage" id="yDmH0d" css="yDmH0d"><div jscontroller="pc62j" jsmodel="iTeaXe" jsaction="rcuQ6b:WYd;GvneHb:og1FDd;vbaUQc:uAM5ec;"><div jscontroller="X4BaPc" jsaction="rcuQ6b:WYd;o6xM5b:Pg9eo;HuL2Hd:mHeCvf;VMhF5:FFYy5e;sk3Qmb:HI1Mdd;JIbuQc:rSzFEd(z2EeY),aSaF6e(ilzYPe);"><div jscontroller="o1L5Wb" data-sitename="priyanshu-music-web-player" data-search-scope="1" data-universe="1" jsmodel="fNFZH" jsaction="Pe9H6d:cZFEp;O0t7nc:cC5KLb;WyADff:AQk9Jb;WMZaJ:VsGN3;hJluRd:UADL7b;zuqEgd:HI9w0;tr6QDd:Y8aXB;MxH79b:xDkBfb;JIbuQc:SPXMTb(uxAMZ),LjG1Ed(a6mxbb);BNPLhd:TbIyBd;fGqJod:Tb1xee;" jsname="G0jgYd"><div jsname="gYwusb" class="p9b27"></div><div jscontroller="RrXLpc" jsname="XeeWQc" role="banner" jsaction="keydown:uiKYid(OH0EC);rcuQ6b:WYd;zuqEgd:ufqpf;JIbuQc:XfTnxb(lfEfFf),AlTiYc(GeGHKb),AlTiYc(m1xNUe),zZlNMe(pZn8Oc);YqO5N:ELcyfe;"><div jsname="bF1uUb" class="BuY5Fd" jsaction="click:xVuwSc;"></div><div jsname="MVsrn" class="TbNlJb "><div role="button" class="U26fgb mUbCce fKz7Od h3nfre M9Bg4d" jscontroller="VXdfxd" jsaction="click:cOuCgd; mousedown:UX7yZ; mouseup:lbsD7e; mouseenter:tfO1Yc; mouseleave:JywGue; focus:AHmuwe; blur:O22p3e; contextmenu:mg9Pef;touchstart:p6p2H; touchmove:FwuNnf; touchend:yfqBxc(preventDefault=true); touchcancel:JMtRjd;" jsshadow jsname="GeGHKb" aria-label="Back to site" aria-disabled="false" tabindex="0" data-tooltip="Back to site" data-tooltip-vertical-offset="-12" data-tooltip-horizontal-offset="0"><div class="VTBa7b MbhUzd" jsname="ksKsZd"></div><span jsslot class="xjKiLb"><span class="Ce1Y1c" style="top: -12px"><svg class="V4YR2c" viewBox="0 0 24 24" focusable="false"><path d="M0 0h24v24H0z" fill="none"/><path d="M20 11H7.83l5.59-5.59L12 4l-8 8 8 8 1.41-1.41L7.83 13H20v-2z"/></svg></span></span></div><div class="E2UJ5" jsname="M6JdT"><div class="rFrNMe b7AJhc zKHdkd" jscontroller="pxq3x" jsaction="clickonly:KjsqPd; focus:Jt1EX; blur:fpfTEe; input:Lg5SV" jsshadow jsname="OH0EC" aria-expanded="true"><div class="aCsJod oJeWuf"><div class="aXBtI I0VJ4d Wic03c"><span jsslot class="A37UZe qgcB3c iHd5yb"><div role="button" class="U26fgb mUbCce fKz7Od i3PoXe M9Bg4d" jscontroller="VXdfxd" jsaction="click:cOuCgd; mousedown:UX7yZ; mouseup:lbsD7e; mouseenter:tfO1Yc; mouseleave:JywGue; focus:AHmuwe; blur:O22p3e; contextmenu:mg9Pef;touchstart:p6p2H; touchmove:FwuNnf; touchend:yfqBxc(preventDefault=true); touchcancel:JMtRjd;" jsshadow jsname="lfEfFf" aria-label="Search" aria-disabled="false" tabindex="0" data-tooltip="Search" data-tooltip-vertical-offset="-12" data-tooltip-horizontal-offset="0"><div class="VTBa7b MbhUzd" jsname="ksKsZd"></div><span jsslot class="xjKiLb"><span class="Ce1Y1c" style="top: -12px"><svg class="vu8Pwe" viewBox="0 0 24 24" focusable="false"><path d="M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5 16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/><path d="M0 0h24v24H0z" fill="none"/></svg></span></span></div><div class="EmVfjc SKShhf" data-loadingmessage="Loading…" jscontroller="qAKInc" jsaction="animationend:kWijWc;dyRcpb:dyRcpb" jsname="aZ2wEe"><div class="Cg7hO" aria-live="assertive" jsname="vyyg5"></div><div jsname="Hxlbvc" class="xu46lf"><div class="ir3uv uWlRce co39ub"><div class="xq3j6 ERcjC"><div class="X6jHbb GOJTSe"></div></div><div class="HBnAAc"><div class="X6jHbb GOJTSe"></div></div><div class="xq3j6 dj3yTd"><div class="X6jHbb GOJTSe"></div></div></div><div class="ir3uv GFoASc Cn087"><div class="xq3j6 ERcjC"><div class="X6jHbb GOJTSe"></div></div><div class="HBnAAc"><div class="X6jHbb GOJTSe"></div></div><div class="xq3j6 dj3yTd"><div class="X6jHbb GOJTSe"></div></div></div><div class="ir3uv WpeOqd hfsr6b"><div class="xq3j6 ERcjC"><div class="X6jHbb GOJTSe"></div></div><div class="HBnAAc"><div class="X6jHbb GOJTSe"></div></div><div class="xq3j6 dj3yTd"><div class="X6jHbb GOJTSe"></div></div></div><div class="ir3uv rHV3jf EjXFBf"><div class="xq3j6 ERcjC"><div class="X6jHbb GOJTSe"></div></div><div class="HBnAAc"><div class="X6jHbb GOJTSe"></div></div><div class="xq3j6 dj3yTd"><div class="X6jHbb GOJTSe"></div></div></div></div></div><div role="button" class="U26fgb mUbCce fKz7Od JyJRXe M9Bg4d" jscontroller="VXdfxd" jsaction="click:cOuCgd; mousedown:UX7yZ; mouseup:lbsD7e; mouseenter:tfO1Yc; mouseleave:JywGue; focus:AHmuwe; blur:O22p3e; contextmenu:mg9Pef;touchstart:p6p2H; touchmove:FwuNnf; touchend:yfqBxc(preventDefault=true); touchcancel:JMtRjd;" jsshadow jsname="m1xNUe" aria-label="Back to site" aria-disabled="false" tabindex="0" data-tooltip="Back to site" data-tooltip-vertical-offset="-12" data-tooltip-horizontal-offset="0"><div class="VTBa7b MbhUzd" jsname="ksKsZd"></div><span jsslot class="xjKiLb"><span class="Ce1Y1c" style="top: -12px"><svg class="V4YR2c" viewBox="0 0 24 24" focusable="false"><path d="M0 0h24v24H0z" fill="none"/><path d="M20 11H7.83l5.59-5.59L12 4l-8 8 8 8 1.41-1.41L7.83 13H20v-2z"/></svg></span></span></div></span><div class="Xb9hP"><input type="search" class="whsOnd zHQkBf" jsname="YPqjbf" autocomplete="off" tabindex="0" aria-label="Search this site" value="" aria-disabled="false" autofocus role="combobox" data-initial-value=""/><div jsname="LwH6nd" class="ndJi5d snByac" aria-hidden="true">Search this site</div></div><span jsslot class="A37UZe sxyYjd MQL3Ob"><div role="button" class="U26fgb mUbCce fKz7Od Kk06A M9Bg4d" jscontroller="VXdfxd" jsaction="click:cOuCgd; mousedown:UX7yZ; mouseup:lbsD7e; mouseenter:tfO1Yc; mouseleave:JywGue; focus:AHmuwe; blur:O22p3e; contextmenu:mg9Pef;touchstart:p6p2H; touchmove:FwuNnf; touchend:yfqBxc(preventDefault=true); touchcancel:JMtRjd;" jsshadow jsname="pZn8Oc" aria-label="Clear search" aria-disabled="false" tabindex="0" data-tooltip="Clear search" data-tooltip-vertical-offset="-12" data-tooltip-horizontal-offset="0"><div class="VTBa7b MbhUzd" jsname="ksKsZd"></div><span jsslot class="xjKiLb"><span class="Ce1Y1c" style="top: -12px"><svg class="fAUEUd" viewBox="0 0 24 24" focusable="false"><path d="M19 6.41L17.59 5 12 10.59 6.41 5 5 6.41 10.59 12 5 17.59 6.41 19 12 13.41 17.59 19 19 17.59 13.41 12z"></path><path d="M0 0h24v24H0z" fill="none"></path></svg></span></span></div></span><div class="i9lrp mIZh1c"></div><div jsname="XmnwAc" class="OabDMe cXrdqd"></div></div></div><div class="LXRPh"><div jsname="ty6ygf" class="ovnfwe Is7Fhb"></div></div></div><div class="InHK7" jsname="aN0umc"><div class="GG9xTc" jsaction="click:wTqBkf;" jsname="e7EaC" tabindex="0" aria-label="Embedded Files"><svg class="vu8Pwe KYLCw" viewBox="0 0 24 24" focusable="false"><path d="M15.5 14h-.79l-.28-.27C15.41 12.59 16 11.11 16 9.5 16 5.91 13.09 3 9.5 3S3 5.91 3 9.5 5.91 16 9.5 16c1.61 0 3.09-.59 4.23-1.57l.27.28v.79l5 4.99L20.49 19l-4.99-5zm-6 0C7.01 14 5 11.99 5 9.5S7.01 5 9.5 5 14 7.01 14 9.5 11.99 14 9.5 14z"/><path d="M0 0h24v24H0z" fill="none"/></svg><span class="HCIIgf">Embedded Files</span></div></div></div></div></div></div><div jsname="tiN4bf"><style nonce="v9GU1erRFkbsw_L5JEILaQ">.rrJNTc{opacity: 0;}.bKy5e{pointer-events: none; position: absolute; top: 0;}</style><div class="bKy5e"><div class="rrJNTc" tabindex="-1"><div class="VfPpkd-dgl2Hf-ppHlrf-sM5MNb" data-is-touch-wrapper='true'><button class="VfPpkd-LgbsSe VfPpkd-LgbsSe-OWXEXe-dgl2Hf LjDxcd XhPA0b LQeN7 WsSUlf jz7fPb" jscontroller="soHxf" jsaction="click:cOuCgd; mousedown:UX7yZ; mouseup:lbsD7e; mouseenter:tfO1Yc; mouseleave:JywGue; touchstart:p6p2H; touchmove:FwuNnf; touchend:yfqBxc; touchcancel:JMtRjd; focus:AHmuwe; blur:O22p3e; contextmenu:mg9Pef;mlnRJb:fLiPzd;" data-idom-class="LjDxcd XhPA0b LQeN7 WsSUlf jz7fPb" jsname="z2EeY" tabindex="0"><div class="VfPpkd-Jh9lGc"></div><div class="VfPpkd-J1Ukfc-LhBDec"></div><div class="VfPpkd-RLmnJb"></div><span jsname="V67aGc" class="VfPpkd-vQzf8d">Skip to main content</span></button></div><div class="VfPpkd-dgl2Hf-ppHlrf-sM5MNb" data-is-touch-wrapper='true'><button class="VfPpkd-LgbsSe VfPpkd-LgbsSe-OWXEXe-dgl2Hf LjDxcd XhPA0b LQeN7 WsSUlf br90J" jscontroller="soHxf" jsaction="click:cOuCgd; mousedown:UX7yZ; mouseup:lbsD7e; mouseenter:tfO1Yc; mouseleave:JywGue; touchstart:p6p2H; touchmove:FwuNnf; touchend:yfqBxc; touchcancel:JMtRjd; focus:AHmuwe; blur:O22p3e; contextmenu:mg9Pef;mlnRJb:fLiPzd;" data-idom-class="LjDxcd XhPA0b LQeN7 WsSUlf br90J" jsname="ilzYPe" tabindex="0"><div class="VfPpkd-Jh9lGc"></div><div class="VfPpkd-J1Ukfc-LhBDec"></div><div class="VfPpkd-RLmnJb"></div><span jsname="V67aGc" class="VfPpkd-vQzf8d">Skip to navigation</span></button></div></div></div><div class="M63kCb N63NQ"></div><div class="QZ3zWd"><div class="fktJzd AKpWA vS6Uxe fOU46b G9Qloe XeSM4 XxIgdb" jsname="UzWXSb" data-uses-custom-theme="false" data-legacy-theme-name="LabelMaker" data-legacy-theme-font-kit="Heavy" data-legacy-theme-color-kit="DarkGrey" jscontroller="Md9ENb" jsaction="gsiSmd:Ffcznf;yj5fUd:cpPetb;HNXL3:q0Vyke;e2SXKd:IPDu5e;BdXpgd:nhk7K;rcuQ6b:WYd;"><header id="atIdViewHeader"><div style="position:fixed; width: 100%; z-index: 100;"><div id="docs-banner-container"><div id="docs-banners"><div id="HB1eCd-mzNpsf-r8s4j-ORHb"></div><div id="HB1eCd-TZk80d-r8s4j-ORHb" aria-live="assertive" aria-atomic="true"></div><div id="HB1eCd-Vkfede-rJCtOc-b3rLgd-ORHb" aria-live="assertive" aria-atomic="true"></div></div><div class="HB1eCd-Vkfede-NBtyUd-PvRhvb-LwH6nd"></div></div></div><div class="BbxBP GBy4H K5Zlne" jsname="WA9qLc" jscontroller="RQOkef" jsaction="rcuQ6b:ywL4Jf;VbOlFf:ywL4Jf;FaOgy:ywL4Jf; keydown:Hq2uPe; wheel:Ut4Ahc;" data-top-navigation="true" data-is-preview="false"><div class="VLoccc K5Zlne ELAV1d U8eYrb" style="background-color:rgb(0, 0, 0);" jsname="rtFGi"><div class="Pvc6xe"><div jsname="I8J07e" class="TlfmSc YSH9J"><a class="GAuSPc" jsname="jIujaf" href="/view/priyanshu-music-web-player/full-page-embed"><img src="https://sites.google.com/sitesv-images-rt/APXyLQczbOWLoL8trW-vKyiwsFK6krUguxEubm5U0Zs_C_9bqAbn3L9HLraeSLsjyxruNOYWYpZuFIGnsPZ4FhRsvuh66HpEZlAVO4Pw6l38fi16X9ZEp5Ye_1FucN5KigZAPZfFo3Q6XLAXn3AsKhUyRuzjhG9agYKJVLf46os43Gc1HM392sGiwUGIfUQqbAg=w16383" class="lzy1Td" role="img" aria-label="Site home" jsname="SwcDWb"></a>&nbsp;</div></div><div jsname="mADGA" class="zDUgLc" style="background-color:rgb(0, 0, 0);"></div></div></div></header><div jsname="ZBtY8b" tabindex="-1" class="UtePc RCETm kz4BIe Tw5Lhf" dir="ltr"><div class="DUndBc "><div jscontroller="VYKRW" jsaction="rcuQ6b:rcuQ6b;" class="Pe0Cwb GMX0Ib"><div class="WIdY2d M1aSXe"><div jsname="WXxXjd" style="padding-top: 52.7148128624%"></div><div class="YMEQtf"><div jsname="jkaScf" jscontroller="szRU7e" class="w536ob" data-enable-interaction="true" data-url="https://1203399007-atari-embeds.googleusercontent.com/embeds/928209f300890cc864ba5f6dbbfbf517/inner-frame-minified.html" data-code="&lt;!DOCTYPE html&gt;
&lt;html lang=&quot;en&quot; class=&quot;dark&quot;&gt;
&lt;head&gt;
  &lt;meta charset=&quot;UTF-8&quot; /&gt;
  &lt;meta name=&quot;viewport&quot; content=&quot;width=device-width, initial-scale=1.0&quot; /&gt;
  &lt;title&gt;Priyanshu Music — Web Player: Stream Real Music &amp;amp; Playlists&lt;/title&gt;
  &lt;script src=&quot;https://cdn.tailwindcss.com&quot;&gt;&lt;/script&gt;
  &lt;style&gt;
    :root {
      --bg-base: #121212;
      --bg-elevated: #181818;
      --bg-highlight: #282828;
      --bg-press: #000000;
      --text-base: #ffffff;
      --text-subdued: #b3b3b3;
      --essential-bright-accent: #1ed760;
      --essential-bright-accent-hover: #1fdf64;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      background-color: #000000;
      color: var(--text-base);
      font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, Helvetica, Arial, sans-serif;
      overflow: hidden;
      user-select: none;
    }

    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(255, 255, 255, 0.22);
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(255, 255, 255, 0.38);
    }

    .carousel-row {
      display: grid;
      grid-auto-flow: column;
      grid-auto-columns: minmax(165px, 185px);
      gap: 16px;
      overflow-x: auto;
      padding-bottom: 8px;
      scroll-behavior: smooth;
    }
    .carousel-row::-webkit-scrollbar {
      height: 6px;
    }

    .priyanshu-card {
      background-color: var(--bg-elevated);
      border-radius: 8px;
      padding: 14px;
      transition: background-color 0.22s ease;
      cursor: pointer;
      position: relative;
    }
    .priyanshu-card:hover {
      background-color: var(--bg-highlight);
    }
    .priyanshu-card .play-fab {
      opacity: 0;
      transform: translateY(8px);
      transition: opacity 0.22s ease, transform 0.22s ease, background-color 0.15s ease;
      box-shadow: 0 8px 16px rgba(0, 0, 0, 0.45);
    }
    .priyanshu-card:hover .play-fab,
    .priyanshu-card.is-playing .play-fab {
      opacity: 1;
      transform: translateY(0);
    }
    .play-fab:hover {
      background-color: var(--essential-bright-accent-hover);
      transform: scale(1.05) !important;
    }

    input[type=&quot;range&quot;].priyanshu-range {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
    }
    input[type=&quot;range&quot;].priyanshu-range::-webkit-slider-runnable-track {
      height: 4px;
      border-radius: 9999px;
    }
    input[type=&quot;range&quot;].priyanshu-range::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 12px;
      height: 12px;
      border-radius: 9999px;
      background: #ffffff;
      margin-top: -4px;
      opacity: 0;
      transition: opacity 0.15s ease;
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
    }
    .range-group:hover input[type=&quot;range&quot;].priyanshu-range::-webkit-slider-thumb,
    input[type=&quot;range&quot;].priyanshu-range:focus::-webkit-slider-thumb {
      opacity: 1;
    }

    @keyframes eqBounce {
      0%, 100% { height: 25%; }
      50% { height: 100%; }
    }
    .eq-bar {
      width: 3px;
      background-color: #1ed760;
      border-radius: 2px;
      animation: eqBounce 0.75s ease-in-out infinite;
    }
    .eq-bar:nth-child(2) { animation-delay: 0.2s; }
    .eq-bar:nth-child(3) { animation-delay: 0.4s; }
  &lt;/style&gt;
&lt;/head&gt;
&lt;body class=&quot;h-screen w-screen flex flex-col bg-black text-white&quot;&gt;

  &lt;!-- Local file:// Origin Warning Banner (YouTube Error 153 Info) --&gt;
  &lt;div id=&quot;fileProtocolBanner&quot; class=&quot;hidden bg-amber-500/15 border-b border-amber-400/30 px-4 py-1.5 flex items-center justify-between text-[11px] text-amber-200 shrink-0&quot;&gt;
    &lt;div class=&quot;flex items-center gap-2 truncate&quot;&gt;
      &lt;span class=&quot;font-bold text-amber-300 shrink-0&quot;&gt;Local File Notice:&lt;/span&gt;
      &lt;span class=&quot;truncate&quot;&gt;YouTube embeds require &lt;code class=&quot;bg-black/40 px-1.5 py-0.5 rounded text-white&quot;&gt;http://localhost&lt;/code&gt; (run &lt;code class=&quot;bg-black/40 px-1.5 py-0.5 rounded text-white&quot;&gt;python -m http.server 8000&lt;/code&gt;) to avoid YouTube Error 153. Built-in Studio Audio fallback is active.&lt;/span&gt;
    &lt;/div&gt;
    &lt;button type=&quot;button&quot; onclick=&quot;this.parentElement.classList.add(&#39;hidden&#39;)&quot; class=&quot;text-amber-300 hover:text-white ml-2 shrink-0&quot;&gt;✕&lt;/button&gt;
  &lt;/div&gt;

  &lt;!-- Top Branding &amp; Quick Status Strip --&gt;
  &lt;div class=&quot;bg-[#181818] border-b border-white/10 px-4 py-1.5 flex items-center justify-between text-[11px] text-[#b3b3b3] shrink-0&quot;&gt;
    &lt;div class=&quot;flex items-center gap-2 truncate&quot;&gt;
      &lt;span class=&quot;inline-block w-2 h-2 rounded-full bg-[#1ed760] shrink-0&quot;&gt;&lt;/span&gt;
      &lt;span class=&quot;truncate&quot;&gt;&lt;strong class=&quot;text-white&quot;&gt;Priyanshu Music&lt;/strong&gt; — Search any song on YouTube &amp;amp; play directly on this page, or import your whole Spotify playlist.&lt;/span&gt;
    &lt;/div&gt;
    &lt;div class=&quot;flex items-center gap-2.5 shrink-0 ml-2&quot;&gt;
      &lt;button type=&quot;button&quot; id=&quot;audioEngineBtn&quot; onclick=&quot;toggleAudioEngine()&quot; class=&quot;px-2.5 py-0.5 rounded-full bg-[#282828] hover:bg-[#333333] text-white font-semibold border border-white/10 transition-colors&quot;&gt;
        Player: YouTube + Studio Audio
      &lt;/button&gt;
      &lt;button type=&quot;button&quot; onclick=&quot;openSpotifyImportModal()&quot; class=&quot;text-[#1ed760] hover:underline font-bold&quot;&gt;
        + Import Whole Spotify Playlist
      &lt;/button&gt;
    &lt;/div&gt;
  &lt;/div&gt;

  &lt;!-- Main Workspace (Left Sidebar + Center Viewport + Right Docked YouTube Player Drawer) --&gt;
  &lt;div class=&quot;flex-1 flex gap-2 p-2 pb-0 overflow-hidden min-h-0&quot;&gt;

    &lt;!-- Desktop Left Sidebar --&gt;
    &lt;aside class=&quot;hidden md:flex flex-col w-[265px] lg:w-[295px] gap-2 shrink-0 h-full&quot;&gt;
      &lt;!-- Top Nav Box --&gt;
      &lt;div class=&quot;bg-[#121212] rounded-xl p-4 space-y-4&quot;&gt;
        &lt;!-- Priyanshu Music Brand Logo --&gt;
        &lt;button type=&quot;button&quot; onclick=&quot;navigateTo(&#39;home&#39;)&quot; class=&quot;flex items-center gap-2.5 text-left focus:outline-none group&quot;&gt;
          &lt;div class=&quot;w-9 h-9 rounded-full bg-[#1ed760] flex items-center justify-center text-black shadow-md group-hover:scale-105 transition-transform&quot;&gt;
            &lt;svg class=&quot;w-5 h-5&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;
              &lt;path d=&quot;M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm4.59 14.42c-.18.3-.56.39-.86.21-2.35-1.44-5.31-1.76-8.8-.96-.34.08-.68-.13-.76-.47-.08-.34.13-.68.47-.76 3.82-.87 7.1-.5 9.74 1.12.3.18.39.56.21.86zm1.22-2.72c-.23.37-.71.49-1.08.26-2.69-1.65-6.79-2.13-9.97-1.17-.42.13-.86-.11-.99-.52-.13-.42.11-.86.52-.99 3.63-1.1 8.15-.57 11.25 1.34.37.23.49.71.27 1.08zm.11-2.83C14.69 8.95 9.37 8.77 6.29 9.7c-.49.15-1.01-.13-1.16-.62-.15-.49.13-1.01.62-1.16 3.54-1.07 9.42-.87 13.14 1.34.44.26.59.84.33 1.28-.26.44-.83.59-1.3.33z&quot;/&gt;
            &lt;/svg&gt;
          &lt;/div&gt;
          &lt;div class=&quot;leading-tight&quot;&gt;
            &lt;span class=&quot;text-lg font-extrabold tracking-tight text-white block&quot;&gt;Priyanshu Music&lt;/span&gt;
            &lt;span class=&quot;text-[10px] font-medium text-[#b3b3b3] tracking-widest uppercase&quot;&gt;P R I Y A N S H U&lt;/span&gt;
          &lt;/div&gt;
        &lt;/button&gt;

        &lt;!-- Primary Navigation Links --&gt;
        &lt;nav class=&quot;space-y-1&quot;&gt;
          &lt;button type=&quot;button&quot; data-nav=&quot;home&quot; onclick=&quot;navigateTo(&#39;home&#39;)&quot; class=&quot;nav-btn w-full flex items-center gap-4 px-3 py-2.5 rounded-lg text-sm font-bold text-white bg-white/10 transition-colors&quot;&gt;
            &lt;svg class=&quot;w-6 h-6 shrink-0&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;
              &lt;path d=&quot;M13.5 1.515a3 3 0 0 0-3 0L3 5.845a2 2 0 0 0-1 1.732V21a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1v-6h4v6a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1V7.577a2 2 0 0 0-1-1.732z&quot;/&gt;
            &lt;/svg&gt;
            &lt;span&gt;Home&lt;/span&gt;
          &lt;/button&gt;

          &lt;button type=&quot;button&quot; data-nav=&quot;search&quot; onclick=&quot;navigateTo(&#39;search&#39;)&quot; class=&quot;nav-btn w-full flex items-center gap-4 px-3 py-2.5 rounded-lg text-sm font-bold text-[#b3b3b3] hover:text-white transition-colors&quot;&gt;
            &lt;svg class=&quot;w-6 h-6 shrink-0&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;
              &lt;path d=&quot;M10.533 1.279c-5.18 0-9.407 4.14-9.407 9.279s4.226 9.279 9.407 9.279c2.234 0 4.29-.77 5.907-2.058l4.353 4.353a1 1 0 1 0 1.414-1.414l-4.344-4.344a9.157 9.157 0 0 0 2.077-5.816c0-5.14-4.226-9.28-9.407-9.28zm-7.407 9.279c0-4.006 3.302-7.28 7.407-7.28s7.407 3.274 7.407 7.28-3.302 7.279-7.407 7.279-7.407-3.273-7.407-7.28z&quot;/&gt;
            &lt;/svg&gt;
            &lt;span&gt;Search YouTube&lt;/span&gt;
          &lt;/button&gt;
        &lt;/nav&gt;
      &lt;/div&gt;

      &lt;!-- Library Sidebar Card --&gt;
      &lt;div class=&quot;bg-[#121212] rounded-xl flex-1 flex flex-col min-h-0 p-3&quot;&gt;
        &lt;div class=&quot;flex items-center justify-between px-2 py-1.5 mb-2&quot;&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;navigateTo(&#39;library&#39;)&quot; class=&quot;flex items-center gap-3 text-[#b3b3b3] hover:text-white transition-colors font-bold text-sm&quot;&gt;
            &lt;svg class=&quot;w-6 h-6&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;
              &lt;path d=&quot;M14.5 2.134a1 1 0 0 1 1 0l6 3.464a1 1 0 0 1 .5.866V21a1 1 0 0 1-1 1h-6a1 1 0 0 1-1-1V3a1 1 0 0 1 .5-.866M16 4.732V20h4V7.041zM3 22a1 1 0 0 1-1-1V3a1 1 0 0 1 2 0v18a1 1 0 0 1-1 1m6 0a1 1 0 0 1-1-1V3a1 1 0 0 1 2 0v18a1 1 0 0 1-1 1&quot;/&gt;
            &lt;/svg&gt;
            &lt;span&gt;Your Library&lt;/span&gt;
          &lt;/button&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;createEmptyPlaylist()&quot; title=&quot;Create new playlist&quot; class=&quot;w-8 h-8 rounded-full hover:bg-[#282828] flex items-center justify-center text-[#b3b3b3] hover:text-white transition-colors&quot;&gt;
            &lt;svg class=&quot;w-4 h-4&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;
              &lt;path d=&quot;M15.25 8a.75.75 0 0 1-.75.75H8.75v5.75a.75.75 0 0 1-1.5 0V8.75H1.5a.75.75 0 0 1 0-1.5h5.75V1.5a.75.75 0 0 1 1.5 0v5.75h5.75a.75.75 0 0 1 .75.75z&quot;/&gt;
            &lt;/svg&gt;
          &lt;/button&gt;
        &lt;/div&gt;

        &lt;!-- Prominent Import Whole Spotify Playlist Button in Sidebar --&gt;
        &lt;button
          type=&quot;button&quot;
          onclick=&quot;openSpotifyImportModal()&quot;
          class=&quot;w-full mb-3 py-2 px-3 rounded-xl bg-[#1ed760]/15 hover:bg-[#1ed760]/25 border border-[#1ed760]/40 text-[#1ed760] text-xs font-bold flex items-center justify-center gap-2 transition-colors&quot;
        &gt;
          &lt;svg class=&quot;w-4 h-4 shrink-0&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;
            &lt;path d=&quot;M19 13h-6v6h-2v-6H5v-2h6V5h2v6h6v2z&quot;/&gt;
          &lt;/svg&gt;
          &lt;span&gt;Import Spotify Playlist&lt;/span&gt;
        &lt;/button&gt;

        &lt;!-- Library Filter Pills --&gt;
        &lt;div class=&quot;flex items-center gap-2 px-1 mb-3&quot;&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;navigateTo(&#39;library&#39;)&quot; class=&quot;px-3 py-1 rounded-full bg-[#282828] hover:bg-[#333333] text-xs font-medium text-white transition-colors&quot;&gt;
            Your Playlists
          &lt;/button&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;navigateTo(&#39;library&#39;)&quot; class=&quot;px-3 py-1 rounded-full bg-[#282828] hover:bg-[#333333] text-xs font-medium text-white transition-colors&quot;&gt;
            Liked (&lt;span id=&quot;sidebarLikedCount&quot;&gt;8&lt;/span&gt;)
          &lt;/button&gt;
        &lt;/div&gt;

        &lt;!-- Saved Library List --&gt;
        &lt;div id=&quot;sidebarLibraryList&quot; class=&quot;flex-1 overflow-y-auto space-y-1 pr-1&quot;&gt;
          &lt;!-- Populated dynamically --&gt;
        &lt;/div&gt;
      &lt;/div&gt;
    &lt;/aside&gt;

    &lt;!-- Main Scrollable Viewport --&gt;
    &lt;main id=&quot;mainScrollContainer&quot; class=&quot;flex-1 bg-[#121212] rounded-xl overflow-y-auto relative flex flex-col min-w-0&quot;&gt;
      &lt;!-- Sticky Top Header Bar --&gt;
      &lt;header class=&quot;sticky top-0 z-30 bg-[#121212]/90 backdrop-blur-md px-4 sm:px-6 py-3.5 flex items-center justify-between gap-3&quot;&gt;
        &lt;!-- Left: Always-Accessible Search Bar &amp; Mobile Brand --&gt;
        &lt;div class=&quot;flex items-center gap-3 flex-1 min-w-0&quot;&gt;
          &lt;!-- Mobile Brand Icon --&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;navigateTo(&#39;home&#39;)&quot; class=&quot;flex md:hidden items-center gap-2 shrink-0&quot;&gt;
            &lt;div class=&quot;w-8 h-8 rounded-full bg-[#1ed760] flex items-center justify-center text-black&quot;&gt;
              &lt;svg class=&quot;w-5 h-5&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;
                &lt;path d=&quot;M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm4.59 14.42c-.18.3-.56.39-.86.21-2.35-1.44-5.31-1.76-8.8-.96-.34.08-.68-.13-.76-.47-.08-.34.13-.68.47-.76 3.82-.87 7.1-.5 9.74 1.12.3.18.39.56.21.86zm1.22-2.72c-.23.37-.71.49-1.08.26-2.69-1.65-6.79-2.13-9.97-1.17-.42.13-.86-.11-.99-.52-.13-.42.11-.86.52-.99 3.63-1.1 8.15-.57 11.25 1.34.37.23.49.71.27 1.08zm.11-2.83C14.69 8.95 9.37 8.77 6.29 9.7c-.49.15-1.01-.13-1.16-.62-.15-.49.13-1.01.62-1.16 3.54-1.07 9.42-.87 13.14 1.34.44.26.59.84.33 1.28-.26.44-.83.59-1.3.33z&quot;/&gt;
              &lt;/svg&gt;
            &lt;/div&gt;
            &lt;span class=&quot;font-extrabold text-sm tracking-tight&quot;&gt;Priyanshu Music&lt;/span&gt;
          &lt;/button&gt;

          &lt;!-- Global Search Bar (Works from Home or Search tab; pressing Enter plays live on YouTube!) --&gt;
          &lt;form onsubmit=&quot;handleSearchSubmit(event)&quot; class=&quot;flex-1 max-w-lg relative flex items-center&quot;&gt;
            &lt;svg class=&quot;w-4 h-4 text-[#b3b3b3] absolute left-3.5 pointer-events-none&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;
              &lt;path d=&quot;M10.533 1.279c-5.18 0-9.407 4.14-9.407 9.279s4.226 9.279 9.407 9.279c2.234 0 4.29-.77 5.907-2.058l4.353 4.353a1 1 0 1 0 1.414-1.414l-4.344-4.344a9.157 9.157 0 0 0 2.077-5.816c0-5.14-4.226-9.28-9.407-9.28zm-7.407 9.279c0-4.006 3.302-7.28 7.407-7.28s7.407 3.274 7.407 7.28-3.302 7.279-7.407 7.279-7.407-3.273-7.407-7.28z&quot;/&gt;
            &lt;/svg&gt;
            &lt;input
              id=&quot;searchInput&quot;
              type=&quot;text&quot;
              placeholder=&quot;Search any song on YouTube &amp; play here (e.g. Chaleya, Starboy)...&quot;
              oninput=&quot;handleSearchInput(this.value)&quot;
              class=&quot;w-full rounded-full bg-[#282828] hover:bg-[#323232] focus:bg-[#323232] border border-transparent focus:border-white/40 pl-10 pr-24 py-2 text-xs sm:text-sm text-white placeholder-[#b3b3b3] focus:outline-none transition-colors&quot;
            /&gt;
            &lt;button
              id=&quot;clearSearchBtn&quot;
              type=&quot;button&quot;
              onclick=&quot;clearSearch()&quot;
              class=&quot;hidden absolute right-20 text-[#b3b3b3] hover:text-white text-xs px-1&quot;
              aria-label=&quot;Clear search&quot;
            &gt;
              ✕
            &lt;/button&gt;
            &lt;button
              type=&quot;submit&quot;
              class=&quot;absolute right-1.5 rounded-full bg-[#1ed760] hover:bg-[#1fdf64] text-black text-[11px] font-bold px-3 py-1 transition-colors&quot;
            &gt;
              Play YT
            &lt;/button&gt;
          &lt;/form&gt;
        &lt;/div&gt;

        &lt;!-- Right: Import Spotify Playlist + Video Drawer Toggle + Priyanshu Profile Badge &#39;P&#39; --&gt;
        &lt;div class=&quot;flex items-center gap-2 shrink-0&quot;&gt;
          &lt;button
            type=&quot;button&quot;
            onclick=&quot;openSpotifyImportModal()&quot;
            class=&quot;hidden sm:inline-flex rounded-full bg-[#282828] hover:bg-[#333333] border border-white/15 text-white text-xs font-bold px-3.5 py-1.5 transition-colors items-center gap-1.5&quot;
          &gt;
            &lt;span class=&quot;text-[#1ed760] font-extrabold&quot;&gt;+&lt;/span&gt;
            &lt;span&gt;Import Spotify Playlist&lt;/span&gt;
          &lt;/button&gt;

          &lt;button
            type=&quot;button&quot;
            onclick=&quot;toggleRightPanel()&quot;
            id=&quot;toggleVideoPanelBtn&quot;
            class=&quot;rounded-full bg-[#282828] hover:bg-[#333333] text-xs font-semibold text-white px-3 py-1.5 transition-colors&quot;
            title=&quot;Show or hide Now Playing on YouTube panel&quot;
          &gt;
            YouTube Player
          &lt;/button&gt;

          &lt;!-- Circular Profile Badge &#39;P&#39; for Priyanshu --&gt;
          &lt;button
            type=&quot;button&quot;
            onclick=&quot;showToast(&#39;Signed in as Priyanshu (P R I Y A N S H U)&#39;)&quot;
            title=&quot;Priyanshu (P R I Y A N S H U)&quot;
            class=&quot;w-8 h-8 rounded-full bg-[#1ed760] text-black font-extrabold text-sm flex items-center justify-center shadow-md hover:scale-105 transition-transform shrink-0&quot;
          &gt;
            P
          &lt;/button&gt;
        &lt;/div&gt;
      &lt;/header&gt;

      &lt;!-- VIEW 1: HOME --&gt;
      &lt;section id=&quot;view-home&quot; class=&quot;view-section px-4 sm:px-6 pb-24 space-y-7&quot;&gt;
        &lt;!-- Greeting Banner + Category Filter Pills --&gt;
        &lt;div class=&quot;space-y-3 pt-1&quot;&gt;
          &lt;div class=&quot;flex flex-wrap items-baseline justify-between gap-2&quot;&gt;
            &lt;h1 id=&quot;greetingHeading&quot; class=&quot;text-2xl sm:text-3xl font-extrabold tracking-tight&quot;&gt;Good afternoon, Priyanshu&lt;/h1&gt;
            &lt;span class=&quot;text-xs text-[#b3b3b3]&quot;&gt;Welcome to &lt;strong class=&quot;text-white&quot;&gt;Priyanshu Music&lt;/strong&gt;&lt;/span&gt;
          &lt;/div&gt;
          &lt;div class=&quot;flex items-center gap-2 overflow-x-auto pb-1&quot;&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;filterHomeCategory(&#39;all&#39;, this)&quot; class=&quot;home-chip px-3.5 py-1.5 rounded-full text-xs font-semibold bg-white text-black transition-colors&quot;&gt;All&lt;/button&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;filterHomeCategory(&#39;bollywood&#39;, this)&quot; class=&quot;home-chip px-3.5 py-1.5 rounded-full text-xs font-semibold bg-[#282828] hover:bg-[#333333] text-white transition-colors&quot;&gt;Bollywood &amp;amp; Hindi&lt;/button&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;filterHomeCategory(&#39;global&#39;, this)&quot; class=&quot;home-chip px-3.5 py-1.5 rounded-full text-xs font-semibold bg-[#282828] hover:bg-[#333333] text-white transition-colors&quot;&gt;Global Pop &amp;amp; Hip-Hop&lt;/button&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;filterHomeCategory(&#39;lofi&#39;, this)&quot; class=&quot;home-chip px-3.5 py-1.5 rounded-full text-xs font-semibold bg-[#282828] hover:bg-[#333333] text-white transition-colors&quot;&gt;Chill Lo-Fi &amp;amp; Synthwave&lt;/button&gt;
          &lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Quick-Access 2x3 Grid --&gt;
        &lt;div id=&quot;quickPickGrid&quot; class=&quot;grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5&quot;&gt;
          &lt;!-- Populated by JS --&gt;
        &lt;/div&gt;

        &lt;!-- Shelf 1: Trending Bollywood &amp; Global Hits --&gt;
        &lt;div data-home-section=&quot;bollywood&quot; class=&quot;space-y-3&quot;&gt;
          &lt;div class=&quot;flex items-center justify-between&quot;&gt;
            &lt;h2 class=&quot;text-xl font-bold tracking-tight&quot;&gt;Trending Bollywood &amp;amp; Hindi Hits&lt;/h2&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;setCatalogGenre(&#39;Bollywood&#39;)&quot; class=&quot;text-xs font-bold text-[#b3b3b3] hover:underline&quot;&gt;Show all&lt;/button&gt;
          &lt;/div&gt;
          &lt;div id=&quot;bollywoodHitsRow&quot; class=&quot;carousel-row&quot;&gt;&lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Shelf 2: Global Pop &amp; Hip-Hop --&gt;
        &lt;div data-home-section=&quot;global&quot; class=&quot;space-y-3&quot;&gt;
          &lt;div class=&quot;flex items-center justify-between&quot;&gt;
            &lt;h2 class=&quot;text-xl font-bold tracking-tight&quot;&gt;Global Pop &amp;amp; Hip-Hop&lt;/h2&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;setCatalogGenre(&#39;Global Pop&#39;)&quot; class=&quot;text-xs font-bold text-[#b3b3b3] hover:underline&quot;&gt;Show all&lt;/button&gt;
          &lt;/div&gt;
          &lt;div id=&quot;globalHitsRow&quot; class=&quot;carousel-row&quot;&gt;&lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Shelf 3: Popular Artists --&gt;
        &lt;div class=&quot;space-y-3&quot;&gt;
          &lt;div class=&quot;flex items-center justify-between&quot;&gt;
            &lt;h2 class=&quot;text-xl font-bold tracking-tight&quot;&gt;Popular Artists&lt;/h2&gt;
            &lt;span class=&quot;text-xs text-[#b3b3b3]&quot;&gt;Click an artist to play their YouTube mix&lt;/span&gt;
          &lt;/div&gt;
          &lt;div id=&quot;popularArtistsRow&quot; class=&quot;carousel-row&quot;&gt;&lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Shelf 4: Imported Spotify Playlists --&gt;
        &lt;div class=&quot;space-y-3&quot;&gt;
          &lt;div class=&quot;flex items-center justify-between&quot;&gt;
            &lt;h2 class=&quot;text-xl font-bold tracking-tight&quot;&gt;Imported Spotify Playlists&lt;/h2&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;openSpotifyImportModal()&quot; class=&quot;text-xs font-bold text-[#1ed760] hover:underline&quot;&gt;+ Import Whole Playlist&lt;/button&gt;
          &lt;/div&gt;
          &lt;div id=&quot;homeImportedPlaylistsRow&quot; class=&quot;carousel-row&quot;&gt;&lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Shelf 5: Chill Lo-Fi &amp; Synthwave --&gt;
        &lt;div data-home-section=&quot;lofi&quot; class=&quot;space-y-3&quot;&gt;
          &lt;div class=&quot;flex items-center justify-between&quot;&gt;
            &lt;h2 class=&quot;text-xl font-bold tracking-tight&quot;&gt;Chill Lo-Fi &amp;amp; Synthwave&lt;/h2&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;setCatalogGenre(&#39;Lo-Fi &amp; Synth&#39;)&quot; class=&quot;text-xs font-bold text-[#b3b3b3] hover:underline&quot;&gt;Show all&lt;/button&gt;
          &lt;/div&gt;
          &lt;div id=&quot;chillLofiRow&quot; class=&quot;carousel-row&quot;&gt;&lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Shelf 6: Complete Priyanshu Music Catalog --&gt;
        &lt;div class=&quot;space-y-3&quot;&gt;
          &lt;div class=&quot;flex flex-wrap items-center justify-between gap-2&quot;&gt;
            &lt;div&gt;
              &lt;h2 class=&quot;text-xl font-bold tracking-tight&quot;&gt;Priyanshu Music Catalog (&lt;span id=&quot;catalogTotalCount&quot;&gt;32&lt;/span&gt;)&lt;/h2&gt;
              &lt;p class=&quot;text-xs text-[#b3b3b3]&quot;&gt;Click any song to stream directly on YouTube inside this page&lt;/p&gt;
            &lt;/div&gt;
            &lt;div id=&quot;genreFilterPills&quot; class=&quot;flex items-center gap-1.5 overflow-x-auto pb-1&quot;&gt;&lt;/div&gt;
          &lt;/div&gt;
          &lt;div id=&quot;fullCatalogTable&quot; class=&quot;bg-[#181818] rounded-xl divide-y divide-white/5 overflow-hidden&quot;&gt;&lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Footer Credits --&gt;
        &lt;footer class=&quot;pt-6 border-t border-white/10 flex flex-col sm:flex-row items-center justify-between gap-2 text-xs text-[#b3b3b3]&quot;&gt;
          &lt;span&gt;&lt;strong class=&quot;text-white&quot;&gt;Priyanshu Music&lt;/strong&gt; (P R I Y A N S H U) — Educational Music Streaming Web Player&lt;/span&gt;
          &lt;span&gt;Powered by YouTube IFrame Embeds &amp;amp; Spotify oEmbed Importer&lt;/span&gt;
        &lt;/footer&gt;
      &lt;/section&gt;

      &lt;!-- VIEW 2: SEARCH YOUTUBE &amp; CATALOG --&gt;
      &lt;section id=&quot;view-search&quot; class=&quot;view-section hidden px-4 sm:px-6 pb-24 space-y-6&quot;&gt;
        &lt;!-- Live YouTube Search Action Banner (Always visible when typing any query) --&gt;
        &lt;div id=&quot;liveYouTubeSearchBanner&quot; class=&quot;hidden rounded-2xl bg-gradient-to-r from-[#1ed760]/25 via-[#181818] to-[#181818] border border-[#1ed760]/40 p-4 sm:p-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4&quot;&gt;
          &lt;div class=&quot;space-y-1 min-w-0&quot;&gt;
            &lt;span class=&quot;inline-flex items-center gap-1.5 text-[11px] font-bold uppercase tracking-wider text-[#1ed760]&quot;&gt;
              &lt;span class=&quot;w-2 h-2 rounded-full bg-[#1ed760] animate-ping&quot;&gt;&lt;/span&gt;
              Direct YouTube Search &amp;amp; Play
            &lt;/span&gt;
            &lt;h3 class=&quot;text-lg sm:text-xl font-extrabold text-white truncate&quot;&gt;
              Play &quot;&lt;span id=&quot;liveSearchQueryText&quot;&gt;...&lt;/span&gt;&quot; on YouTube right here
            &lt;/h3&gt;
            &lt;p class=&quot;text-xs text-[#b3b3b3]&quot;&gt;
              Loads YouTube&#39;s live search player inside Priyanshu Music so any song in the world plays directly on this page.
            &lt;/p&gt;
          &lt;/div&gt;
          &lt;button
            type=&quot;button&quot;
            onclick=&quot;playLiveYouTubeSearchQuery()&quot;
            class=&quot;px-5 py-2.5 rounded-full bg-[#1ed760] hover:bg-[#1fdf64] text-black text-xs font-extrabold flex items-center gap-2 shadow-lg shrink-0 transition-transform hover:scale-105&quot;
          &gt;
            &lt;svg class=&quot;w-4 h-4&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M3 1.713a.7.7 0 0 1 1.05-.607l10.89 6.288a.7.7 0 0 1 0 1.212L4.05 14.894A.7.7 0 0 1 3 14.288V1.713z&quot;/&gt;&lt;/svg&gt;
            &lt;span&gt;Play on YouTube Now&lt;/span&gt;
          &lt;/button&gt;
        &lt;/div&gt;

        &lt;!-- Browse All Genre Tiles (Shown when search box is empty) --&gt;
        &lt;div id=&quot;searchBrowseCategories&quot; class=&quot;space-y-4&quot;&gt;
          &lt;h2 class=&quot;text-xl font-bold tracking-tight&quot;&gt;Browse &amp;amp; Search YouTube&lt;/h2&gt;
          &lt;div class=&quot;grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-4&quot;&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;quickSearchAndPlay(&#39;Arijit Singh Bollywood Hits&#39;)&quot; class=&quot;h-28 rounded-xl p-4 text-left font-bold text-lg bg-gradient-to-br from-amber-500 to-rose-900 hover:scale-[1.02] transition-transform&quot;&gt;Bollywood &amp;amp; Hindi&lt;/button&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;quickSearchAndPlay(&#39;The Weeknd Pop Hits&#39;)&quot; class=&quot;h-28 rounded-xl p-4 text-left font-bold text-lg bg-gradient-to-br from-emerald-600 to-teal-900 hover:scale-[1.02] transition-transform&quot;&gt;Global Pop&lt;/button&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;quickSearchAndPlay(&#39;Eminem Hip Hop Classics&#39;)&quot; class=&quot;h-28 rounded-xl p-4 text-left font-bold text-lg bg-gradient-to-br from-orange-600 to-neutral-900 hover:scale-[1.02] transition-transform&quot;&gt;Hip-Hop &amp;amp; Rap&lt;/button&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;quickSearchAndPlay(&#39;Synthwave Retrowave Mix&#39;)&quot; class=&quot;h-28 rounded-xl p-4 text-left font-bold text-lg bg-gradient-to-br from-purple-600 to-pink-950 hover:scale-[1.02] transition-transform&quot;&gt;Synthwave &amp;amp; 80s&lt;/button&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;quickSearchAndPlay(&#39;Lofi Hip Hop Beats&#39;)&quot; class=&quot;h-28 rounded-xl p-4 text-left font-bold text-lg bg-gradient-to-br from-sky-600 to-indigo-950 hover:scale-[1.02] transition-transform&quot;&gt;Lo-Fi &amp;amp; Study&lt;/button&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;quickSearchAndPlay(&#39;Alan Walker Electronic&#39;)&quot; class=&quot;h-28 rounded-xl p-4 text-left font-bold text-lg bg-gradient-to-br from-cyan-600 to-blue-950 hover:scale-[1.02] transition-transform&quot;&gt;EDM &amp;amp; Electronic&lt;/button&gt;
          &lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Matching Tracks from Built-in &amp; Imported Catalog --&gt;
        &lt;div id=&quot;searchResultsContainer&quot; class=&quot;hidden space-y-6&quot;&gt;
          &lt;div id=&quot;searchTracksBlock&quot; class=&quot;space-y-3&quot;&gt;
            &lt;h3 class=&quot;text-lg font-bold&quot;&gt;Instant Verified YouTube Tracks&lt;/h3&gt;
            &lt;div id=&quot;searchTracksList&quot; class=&quot;divide-y divide-white/5 bg-[#181818] rounded-xl overflow-hidden&quot;&gt;&lt;/div&gt;
          &lt;/div&gt;
        &lt;/div&gt;
      &lt;/section&gt;

      &lt;!-- VIEW 3: YOUR LIBRARY --&gt;
      &lt;section id=&quot;view-library&quot; class=&quot;view-section hidden px-4 sm:px-6 pb-24 space-y-6&quot;&gt;
        &lt;div class=&quot;flex flex-wrap items-center justify-between gap-3&quot;&gt;
          &lt;div&gt;
            &lt;h1 class=&quot;text-2xl font-bold tracking-tight&quot;&gt;Priyanshu&#39;s Library&lt;/h1&gt;
            &lt;p class=&quot;text-xs text-[#b3b3b3] mt-0.5&quot;&gt;Your liked songs, custom playlists, and imported Spotify playlists&lt;/p&gt;
          &lt;/div&gt;
          &lt;div class=&quot;flex items-center gap-2&quot;&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;createEmptyPlaylist()&quot; class=&quot;px-4 py-2 rounded-full bg-[#282828] hover:bg-[#333333] text-white text-xs font-bold transition-colors&quot;&gt;
              + Create Playlist
            &lt;/button&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;openSpotifyImportModal()&quot; class=&quot;px-4 py-2 rounded-full bg-[#1ed760] hover:bg-[#1fdf64] text-black text-xs font-bold transition-transform hover:scale-105&quot;&gt;
              + Import Whole Spotify Playlist
            &lt;/button&gt;
          &lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Liked Songs Banner --&gt;
        &lt;div class=&quot;rounded-2xl bg-gradient-to-r from-indigo-700 via-purple-700 to-[#181818] p-5 flex flex-col sm:flex-row sm:items-end justify-between gap-4&quot;&gt;
          &lt;div class=&quot;flex items-center gap-4&quot;&gt;
            &lt;div class=&quot;w-16 h-16 sm:w-20 sm:h-20 rounded-xl bg-gradient-to-br from-indigo-500 to-emerald-300 flex items-center justify-center shadow-xl shrink-0&quot;&gt;
              &lt;svg class=&quot;w-9 h-9 text-white&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;
                &lt;path d=&quot;M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z&quot;/&gt;
              &lt;/svg&gt;
            &lt;/div&gt;
            &lt;div&gt;
              &lt;span class=&quot;text-[11px] font-bold uppercase tracking-wider text-white/80&quot;&gt;Playlist&lt;/span&gt;
              &lt;h2 class=&quot;text-2xl sm:text-3xl font-extrabold tracking-tight&quot;&gt;Liked Songs&lt;/h2&gt;
              &lt;p class=&quot;text-xs text-white/80 mt-1&quot;&gt;&lt;span id=&quot;likedHeroCount&quot;&gt;8&lt;/span&gt; saved songs · Priyanshu Music&lt;/p&gt;
            &lt;/div&gt;
          &lt;/div&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;playLikedCollection()&quot; class=&quot;w-12 h-12 rounded-full bg-[#1ed760] hover:bg-[#1fdf64] text-black flex items-center justify-center shadow-xl hover:scale-105 transition-transform self-start sm:self-end&quot; aria-label=&quot;Play Liked Songs&quot;&gt;
            &lt;svg class=&quot;w-6 h-6 ml-0.5&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M8 5v14l11-7z&quot;/&gt;&lt;/svg&gt;
          &lt;/button&gt;
        &lt;/div&gt;

        &lt;!-- Saved &amp; Imported Playlists Grid --&gt;
        &lt;div class=&quot;space-y-3&quot;&gt;
          &lt;h3 class=&quot;text-lg font-bold&quot;&gt;Your Playlists &amp;amp; Spotify Imports&lt;/h3&gt;
          &lt;div id=&quot;libraryPlaylistsGrid&quot; class=&quot;grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4&quot;&gt;&lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Active Selected Playlist Detail Drawer --&gt;
        &lt;div id=&quot;selectedPlaylistDetail&quot; class=&quot;hidden bg-[#181818] rounded-2xl border border-white/10 p-5 space-y-4&quot;&gt;
          &lt;div class=&quot;flex flex-wrap items-center justify-between gap-3&quot;&gt;
            &lt;div class=&quot;flex items-center gap-3.5&quot;&gt;
              &lt;img id=&quot;detailPlCover&quot; src=&quot;&quot; alt=&quot;Playlist cover&quot; class=&quot;w-16 h-16 rounded-lg object-cover bg-[#282828]&quot; /&gt;
              &lt;div&gt;
                &lt;span class=&quot;text-[10px] font-bold uppercase tracking-wider text-[#1ed760]&quot;&gt;Playlist&lt;/span&gt;
                &lt;h3 id=&quot;detailPlTitle&quot; class=&quot;text-xl font-extrabold text-white&quot;&gt;Playlist Title&lt;/h3&gt;
                &lt;p id=&quot;detailPlMeta&quot; class=&quot;text-xs text-[#b3b3b3]&quot;&gt;0 songs&lt;/p&gt;
              &lt;/div&gt;
            &lt;/div&gt;
            &lt;div class=&quot;flex items-center gap-2&quot;&gt;
              &lt;button type=&quot;button&quot; onclick=&quot;playCurrentDetailPlaylist(false)&quot; class=&quot;px-4 py-2 rounded-full bg-[#1ed760] hover:bg-[#1fdf64] text-black text-xs font-extrabold&quot;&gt;
                ▶ Play All
              &lt;/button&gt;
              &lt;button type=&quot;button&quot; onclick=&quot;playCurrentDetailPlaylist(true)&quot; class=&quot;px-4 py-2 rounded-full bg-[#282828] hover:bg-[#333333] text-white text-xs font-bold&quot;&gt;
                ⇄ Shuffle
              &lt;/button&gt;
            &lt;/div&gt;
          &lt;/div&gt;
          &lt;div id=&quot;detailPlTracksList&quot; class=&quot;divide-y divide-white/5&quot;&gt;&lt;/div&gt;
        &lt;/div&gt;

        &lt;!-- Liked Tracks Table --&gt;
        &lt;div class=&quot;space-y-3&quot;&gt;
          &lt;h3 class=&quot;text-lg font-bold&quot;&gt;Liked Songs List&lt;/h3&gt;
          &lt;div class=&quot;bg-[#181818] rounded-xl overflow-hidden&quot;&gt;
            &lt;div id=&quot;likedTracksTable&quot; class=&quot;divide-y divide-white/5&quot;&gt;&lt;/div&gt;
          &lt;/div&gt;
        &lt;/div&gt;
      &lt;/section&gt;
    &lt;/main&gt;

    &lt;!-- Right Dockable Drawer: Now Playing on YouTube --&gt;
    &lt;aside id=&quot;rightVideoPanel&quot; class=&quot;flex flex-col w-full lg:w-[320px] xl:w-[350px] bg-[#121212] rounded-xl p-4 gap-3.5 shrink-0 lg:h-full overflow-y-auto fixed lg:static inset-0 z-40 lg:z-auto hidden lg:flex&quot;&gt;
      &lt;div class=&quot;flex items-center justify-between&quot;&gt;
        &lt;div class=&quot;flex items-center gap-2&quot;&gt;
          &lt;span class=&quot;w-2 h-2 rounded-full bg-[#1ed760]&quot;&gt;&lt;/span&gt;
          &lt;span class=&quot;text-xs font-extrabold uppercase tracking-wider text-white&quot;&gt;Now Playing on YouTube&lt;/span&gt;
        &lt;/div&gt;
        &lt;div class=&quot;flex items-center gap-1.5&quot;&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;toggleVideoCollapse()&quot; id=&quot;collapseVideoBtn&quot; class=&quot;text-xs text-[#b3b3b3] hover:text-white px-2 py-1 rounded hover:bg-white/10&quot;&gt;
            Minimize
          &lt;/button&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;toggleRightPanel()&quot; class=&quot;lg:hidden text-xs text-white bg-[#282828] px-2.5 py-1 rounded-full&quot;&gt;
            Close ✕
          &lt;/button&gt;
        &lt;/div&gt;
      &lt;/div&gt;

      &lt;!-- Real YouTube IFrame Embed Container --&gt;
      &lt;div id=&quot;ytPlayerWrapper&quot; class=&quot;w-full aspect-video rounded-xl overflow-hidden bg-black border border-white/15 shadow-2xl relative transition-all duration-200&quot;&gt;
        &lt;iframe
          id=&quot;ytDirectIframe&quot;
          class=&quot;w-full h-full border-0&quot;
          src=&quot;https://www.youtube.com/embed/W1S9AbHpWFY?enablejsapi=1&amp;rel=0&amp;modestbranding=1&amp;playsinline=1&quot;
          title=&quot;Priyanshu Music YouTube Player&quot;
          allow=&quot;accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share&quot;
          referrerpolicy=&quot;strict-origin-when-cross-origin&quot;
          allowfullscreen
        &gt;&lt;/iframe&gt;
      &lt;/div&gt;

      &lt;!-- Active Track Details Card --&gt;
      &lt;div class=&quot;bg-[#181818] rounded-xl p-3.5 space-y-2 border border-white/5&quot;&gt;
        &lt;div class=&quot;flex items-start justify-between gap-2&quot;&gt;
          &lt;div class=&quot;min-w-0&quot;&gt;
            &lt;h3 id=&quot;sideTrackTitle&quot; class=&quot;text-base font-bold text-white truncate&quot;&gt;Kesariya (Full Song)&lt;/h3&gt;
            &lt;p id=&quot;sideTrackArtist&quot; class=&quot;text-xs text-[#b3b3b3] truncate&quot;&gt;Arijit Singh, Pritam&lt;/p&gt;
          &lt;/div&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;toggleCurrentTrackLike()&quot; id=&quot;sideLikeBtn&quot; class=&quot;text-[#1ed760] text-lg hover:scale-110 transition-transform shrink-0&quot; title=&quot;Save to Liked Songs&quot;&gt;
            ♥
          &lt;/button&gt;
        &lt;/div&gt;
        &lt;div class=&quot;flex items-center justify-between text-[11px] text-[#b3b3b3] pt-1 border-t border-white/5&quot;&gt;
          &lt;span id=&quot;sideTrackAlbum&quot; class=&quot;truncate&quot;&gt;Brahmāstra&lt;/span&gt;
          &lt;span id=&quot;playbackSourceBadge&quot; class=&quot;px-2 py-0.5 rounded-full bg-[#1ed760]/15 text-[#1ed760] font-semibold shrink-0&quot;&gt;YouTube Embed&lt;/span&gt;
        &lt;/div&gt;
      &lt;/div&gt;

      &lt;!-- Optional YouTube Data API v3 Key Settings Accordion --&gt;
      &lt;details class=&quot;bg-[#181818] rounded-xl p-3 border border-white/5 text-xs&quot;&gt;
        &lt;summary class=&quot;cursor-pointer font-semibold text-[#b3b3b3] hover:text-white&quot;&gt;YouTube Search Settings (Optional API Key)&lt;/summary&gt;
        &lt;div class=&quot;mt-2.5 space-y-2&quot;&gt;
          &lt;p class=&quot;text-[11px] text-[#b3b3b3]&quot;&gt;Works out-of-the-box with no key using YouTube&#39;s native search player. Optionally add a YouTube Data API v3 key for direct video ID search results:&lt;/p&gt;
          &lt;div class=&quot;flex gap-1.5&quot;&gt;
            &lt;input id=&quot;ytApiKeyInput&quot; type=&quot;password&quot; placeholder=&quot;AIzaSy...&quot; class=&quot;flex-1 rounded-lg bg-[#282828] px-2.5 py-1.5 text-xs text-white focus:outline-none&quot; /&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;saveYtApiKey()&quot; class=&quot;px-3 py-1.5 rounded-lg bg-[#1ed760] text-black font-bold text-xs&quot;&gt;Save&lt;/button&gt;
          &lt;/div&gt;
        &lt;/div&gt;
      &lt;/details&gt;

      &lt;!-- Up Next Queue --&gt;
      &lt;div class=&quot;flex-1 flex flex-col min-h-0 space-y-2&quot;&gt;
        &lt;div class=&quot;flex items-center justify-between&quot;&gt;
          &lt;span class=&quot;text-xs font-bold text-[#b3b3b3]&quot;&gt;Up Next in Queue&lt;/span&gt;
          &lt;button type=&quot;button&quot; onclick=&quot;nextTrack()&quot; class=&quot;text-[11px] font-semibold text-[#1ed760] hover:underline&quot;&gt;Skip Next&lt;/button&gt;
        &lt;/div&gt;
        &lt;div id=&quot;upNextQueueList&quot; class=&quot;flex-1 overflow-y-auto space-y-1.5 pr-1&quot;&gt;&lt;/div&gt;
      &lt;/div&gt;
    &lt;/aside&gt;
  &lt;/div&gt;

  &lt;!-- Mobile Bottom Tab Navigation --&gt;
  &lt;nav class=&quot;md:hidden bg-[#121212] border-t border-white/10 px-2 py-1.5 flex items-center justify-around shrink-0 z-40&quot;&gt;
    &lt;button type=&quot;button&quot; data-nav=&quot;home&quot; onclick=&quot;navigateTo(&#39;home&#39;)&quot; class=&quot;nav-btn flex flex-col items-center gap-0.5 text-[11px] font-medium text-white&quot;&gt;
      &lt;svg class=&quot;w-5 h-5&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M13.5 1.515a3 3 0 0 0-3 0L3 5.845a2 2 0 0 0-1 1.732V21a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1v-6h4v6a1 1 0 0 0 1 1h6a1 1 0 0 0 1-1V7.577a2 2 0 0 0-1-1.732z&quot;/&gt;&lt;/svg&gt;
      &lt;span&gt;Home&lt;/span&gt;
    &lt;/button&gt;
    &lt;button type=&quot;button&quot; data-nav=&quot;search&quot; onclick=&quot;navigateTo(&#39;search&#39;)&quot; class=&quot;nav-btn flex flex-col items-center gap-0.5 text-[11px] font-medium text-[#b3b3b3]&quot;&gt;
      &lt;svg class=&quot;w-5 h-5&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M10.533 1.279c-5.18 0-9.407 4.14-9.407 9.279s4.226 9.279 9.407 9.279c2.234 0 4.29-.77 5.907-2.058l4.353 4.353a1 1 0 1 0 1.414-1.414l-4.344-4.344a9.157 9.157 0 0 0 2.077-5.816c0-5.14-4.226-9.28-9.407-9.28zm-7.407 9.279c0-4.006 3.302-7.28 7.407-7.28s7.407 3.274 7.407 7.28-3.302 7.279-7.407 7.279-7.407-3.273-7.407-7.28z&quot;/&gt;&lt;/svg&gt;
      &lt;span&gt;Search&lt;/span&gt;
    &lt;/button&gt;
    &lt;button type=&quot;button&quot; data-nav=&quot;library&quot; onclick=&quot;navigateTo(&#39;library&#39;)&quot; class=&quot;nav-btn flex flex-col items-center gap-0.5 text-[11px] font-medium text-[#b3b3b3]&quot;&gt;
      &lt;svg class=&quot;w-5 h-5&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M14.5 2.134a1 1 0 0 1 1 0l6 3.464a1 1 0 0 1 .5.866V21a1 1 0 0 1-1 1h-6a1 1 0 0 1-1-1V3a1 1 0 0 1 .5-.866M16 4.732V20h4V7.041zM3 22a1 1 0 0 1-1-1V3a1 1 0 0 1 2 0v18a1 1 0 0 1-1 1m6 0a1 1 0 0 1-1-1V3a1 1 0 0 1 2 0v18a1 1 0 0 1-1 1&quot;/&gt;&lt;/svg&gt;
      &lt;span&gt;Library&lt;/span&gt;
    &lt;/button&gt;
    &lt;button type=&quot;button&quot; onclick=&quot;openSpotifyImportModal()&quot; class=&quot;flex flex-col items-center gap-0.5 text-[11px] font-medium text-[#1ed760]&quot;&gt;
      &lt;svg class=&quot;w-5 h-5&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M19 13h-6v6h-2v-6H5v-2h6V5h2v6h6v2z&quot;/&gt;&lt;/svg&gt;
      &lt;span&gt;Import&lt;/span&gt;
    &lt;/button&gt;
  &lt;/nav&gt;

  &lt;!-- Bottom Now Playing Bar --&gt;
  &lt;footer class=&quot;h-[78px] sm:h-[84px] bg-black border-t border-white/10 px-3 sm:px-4 flex items-center justify-between gap-3 shrink-0 z-50&quot;&gt;
    &lt;!-- Left: Track Cover Thumbnail, Title, Artist, Like Toggle --&gt;
    &lt;div class=&quot;flex items-center gap-3 w-[45%] sm:w-[30%] min-w-0&quot;&gt;
      &lt;div class=&quot;w-12 h-12 sm:w-14 sm:h-14 rounded-md shrink-0 shadow-lg overflow-hidden bg-[#282828] relative&quot;&gt;
        &lt;img id=&quot;playerCoverImg&quot; src=&quot;https://i.ytimg.com/vi/W1S9AbHpWFY/hqdefault.jpg&quot; alt=&quot;Track cover&quot; class=&quot;w-full h-full object-cover&quot; onerror=&quot;this.style.display=&#39;none&#39;&quot; /&gt;
      &lt;/div&gt;
      &lt;div class=&quot;min-w-0 flex-1&quot;&gt;
        &lt;div class=&quot;flex items-center gap-2&quot;&gt;
          &lt;p id=&quot;playerTitle&quot; class=&quot;text-xs sm:text-sm font-semibold text-white truncate&quot;&gt;Kesariya (Full Song)&lt;/p&gt;
          &lt;div id=&quot;playerEq&quot; class=&quot;hidden items-end gap-0.5 h-3 shrink-0&quot;&gt;
            &lt;span class=&quot;eq-bar&quot;&gt;&lt;/span&gt;
            &lt;span class=&quot;eq-bar&quot;&gt;&lt;/span&gt;
            &lt;span class=&quot;eq-bar&quot;&gt;&lt;/span&gt;
          &lt;/div&gt;
        &lt;/div&gt;
        &lt;p id=&quot;playerArtist&quot; class=&quot;text-[11px] sm:text-xs text-[#b3b3b3] truncate&quot;&gt;Arijit Singh, Pritam&lt;/p&gt;
      &lt;/div&gt;
      &lt;button
        id=&quot;playerLikeBtn&quot;
        type=&quot;button&quot;
        onclick=&quot;toggleCurrentTrackLike()&quot;
        aria-label=&quot;Save to Liked Songs&quot;
        class=&quot;p-1.5 text-[#1ed760] hover:scale-110 transition-transform shrink-0&quot;
      &gt;
        &lt;svg class=&quot;w-5 h-5&quot; viewBox=&quot;0 0 24 24&quot; fill=&quot;currentColor&quot;&gt;
          &lt;path d=&quot;M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.54L12 21.35z&quot;/&gt;
        &lt;/svg&gt;
      &lt;/button&gt;
    &lt;/div&gt;

    &lt;!-- Center: Transport Controls + Seekable Progress Bar --&gt;
    &lt;div class=&quot;flex flex-col items-center justify-center flex-1 max-w-[520px] gap-1.5&quot;&gt;
      &lt;div class=&quot;flex items-center gap-4 sm:gap-5&quot;&gt;
        &lt;button id=&quot;shuffleBtn&quot; type=&quot;button&quot; onclick=&quot;toggleShuffle()&quot; title=&quot;Shuffle&quot; class=&quot;hidden sm:inline-flex text-[#b3b3b3] hover:text-white transition-colors&quot;&gt;
          &lt;svg class=&quot;w-4 h-4&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M13.151.922a.75.75 0 1 0-1.06 1.06L13.109 3H11.16a3.75 3.75 0 0 0-2.873 1.34l-6.173 7.356A2.25 2.25 0 0 1 .39 12.5H0V14h.391a3.75 3.75 0 0 0 2.873-1.34l6.173-7.356a2.25 2.25 0 0 1 1.724-.804h1.947l-1.017 1.018a.75.75 0 0 0 1.06 1.06L15.98 3.75 13.15.922zM.391 3.5H0V2h.391c1.109 0 2.16.49 2.873 1.34L4.89 5.277l-.979 1.167-1.796-2.14A2.25 2.25 0 0 0 .39 3.5z&quot;/&gt;&lt;path d=&quot;m7.5 10.723.98-1.167.957 1.14a2.25 2.25 0 0 0 1.724.804h1.947l-1.017-1.018a.75.75 0 1 1 1.06-1.06l2.829 2.828-2.829 2.828a.75.75 0 1 1-1.06-1.06L13.109 13H11.16a3.75 3.75 0 0 1-2.873-1.34l-.787-.938z&quot;/&gt;&lt;/svg&gt;
        &lt;/button&gt;

        &lt;button type=&quot;button&quot; onclick=&quot;prevTrack()&quot; aria-label=&quot;Previous track&quot; class=&quot;text-[#b3b3b3] hover:text-white transition-colors&quot;&gt;
          &lt;svg class=&quot;w-4 h-4 sm:w-5 sm:h-5&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M3.3 1a.7.7 0 0 1 .7.7v5.15l9.95-5.744a.7.7 0 0 1 1.05.606v12.575a.7.7 0 0 1-1.05.607L4 9.149V14.3a.7.7 0 0 1-.7.7H1.7a.7.7 0 0 1-.7-.7V1.7a.7.7 0 0 1 .7-.7h1.6z&quot;/&gt;&lt;/svg&gt;
        &lt;/button&gt;

        &lt;button id=&quot;playPauseBtn&quot; type=&quot;button&quot; onclick=&quot;togglePlayPause()&quot; aria-label=&quot;Play or pause&quot; class=&quot;w-8 h-8 sm:w-9 sm:h-9 rounded-full bg-white hover:scale-105 active:scale-95 text-black flex items-center justify-center transition-transform&quot;&gt;
          &lt;svg id=&quot;playIcon&quot; class=&quot;w-4 h-4 ml-0.5&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M3 1.713a.7.7 0 0 1 1.05-.607l10.89 6.288a.7.7 0 0 1 0 1.212L4.05 14.894A.7.7 0 0 1 3 14.288V1.713z&quot;/&gt;&lt;/svg&gt;
          &lt;svg id=&quot;pauseIcon&quot; class=&quot;w-4 h-4 hidden&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M2.7 1a.7.7 0 0 0-.7.7v12.6a.7.7 0 0 0 .7.7h2.6a.7.7 0 0 0 .7-.7V1.7a.7.7 0 0 0-.7-.7H2.7zm8 0a.7.7 0 0 0-.7.7v12.6a.7.7 0 0 0 .7.7h2.6a.7.7 0 0 0 .7-.7V1.7a.7.7 0 0 0-.7-.7h-2.6z&quot;/&gt;&lt;/svg&gt;
        &lt;/button&gt;

        &lt;button type=&quot;button&quot; onclick=&quot;nextTrack()&quot; aria-label=&quot;Next track&quot; class=&quot;text-[#b3b3b3] hover:text-white transition-colors&quot;&gt;
          &lt;svg class=&quot;w-4 h-4 sm:w-5 sm:h-5&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M12.7 1a.7.7 0 0 0-.7.7v5.15L2.05 1.107A.7.7 0 0 0 1 1.712v12.575a.7.7 0 0 0 1.05.607L12 9.149V14.3a.7.7 0 0 0 .7.7h1.6a.7.7 0 0 0 .7-.7V1.7a.7.7 0 0 0-.7-.7h-1.6z&quot;/&gt;&lt;/svg&gt;
        &lt;/button&gt;

        &lt;button id=&quot;repeatBtn&quot; type=&quot;button&quot; onclick=&quot;toggleRepeat()&quot; title=&quot;Repeat&quot; class=&quot;hidden sm:inline-flex text-[#b3b3b3] hover:text-white transition-colors&quot;&gt;
          &lt;svg class=&quot;w-4 h-4&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M0 4.75A3.75 3.75 0 0 1 3.75 1h8.5A3.75 3.75 0 0 1 16 4.75v5a3.75 3.75 0 0 1-3.75 3.75H9.81l1.018 1.018a.75.75 0 1 1-1.06 1.06L6.939 12.75l2.829-2.828a.75.75 0 1 1 1.06 1.06L9.811 12h2.439a2.25 2.25 0 0 0 2.25-2.25v-5a2.25 2.25 0 0 0-2.25-2.25h-8.5A2.25 2.25 0 0 0 1.5 4.75v5A2.25 2.25 0 0 0 3.75 12H5v1.5H3.75A3.75 3.75 0 0 1 0 9.75v-5z&quot;/&gt;&lt;/svg&gt;
        &lt;/button&gt;
      &lt;/div&gt;

      &lt;!-- Progress Bar Row --&gt;
      &lt;div class=&quot;w-full flex items-center gap-2 range-group&quot;&gt;
        &lt;span id=&quot;currentTimeLabel&quot; class=&quot;text-[11px] text-[#b3b3b3] tabular-nums w-9 text-right&quot;&gt;0:00&lt;/span&gt;
        &lt;input
          id=&quot;progressSlider&quot;
          type=&quot;range&quot;
          min=&quot;0&quot;
          max=&quot;268&quot;
          step=&quot;0.5&quot;
          value=&quot;0&quot;
          oninput=&quot;handleSeek(this.value)&quot;
          class=&quot;priyanshu-range flex-1&quot;
          style=&quot;background: linear-gradient(to right, #1ed760 0%, #4d4d4d 0%);&quot;
        /&gt;
        &lt;span id=&quot;durationLabel&quot; class=&quot;text-[11px] text-[#b3b3b3] tabular-nums w-9&quot;&gt;4:28&lt;/span&gt;
      &lt;/div&gt;
    &lt;/div&gt;

    &lt;!-- Right: Show Video Toggle + Volume Slider --&gt;
    &lt;div class=&quot;hidden sm:flex items-center justify-end gap-3 w-[30%]&quot;&gt;
      &lt;button type=&quot;button&quot; onclick=&quot;toggleRightPanel()&quot; class=&quot;text-[11px] font-semibold text-[#b3b3b3] hover:text-white bg-[#181818] border border-white/10 px-2.5 py-1 rounded-full transition-colors&quot;&gt;
        Watch Video
      &lt;/button&gt;
      &lt;button id=&quot;muteBtn&quot; type=&quot;button&quot; onclick=&quot;toggleMute()&quot; aria-label=&quot;Mute or unmute&quot; class=&quot;text-[#b3b3b3] hover:text-white&quot;&gt;
        &lt;svg class=&quot;w-4 h-4&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M9.741.85a.75.75 0 0 1 .375.65v13a.75.75 0 0 1-1.125.65l-6.925-4a3.642 3.642 0 0 1-1.33-4.967 3.639 3.639 0 0 1 1.33-1.332l6.925-4a.75.75 0 0 1 .75 0zm-6.924 5.3a2.139 2.139 0 0 0 0 3.7l5.8 3.35V2.8l-5.8 3.35zm8.683 4.29V5.56a2.75 2.75 0 0 1 0 4.88z&quot;/&gt;&lt;/svg&gt;
      &lt;/button&gt;
      &lt;div class=&quot;w-24 flex items-center range-group&quot;&gt;
        &lt;input
          id=&quot;volumeSlider&quot;
          type=&quot;range&quot;
          min=&quot;0&quot;
          max=&quot;100&quot;
          step=&quot;1&quot;
          value=&quot;80&quot;
          oninput=&quot;handleVolumeChange(this.value)&quot;
          class=&quot;priyanshu-range w-full&quot;
          style=&quot;background: linear-gradient(to right, #ffffff 80%, #4d4d4d 80%);&quot;
        /&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  &lt;/footer&gt;

  &lt;!-- Toast Notification --&gt;
  &lt;div id=&quot;priyanshuToast&quot; class=&quot;fixed bottom-24 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 translate-y-2 transition-all duration-200&quot;&gt;
    &lt;div id=&quot;priyanshuToastText&quot; class=&quot;rounded-full bg-[#1ed760] text-black font-bold text-xs px-4 py-2 shadow-2xl&quot;&gt;
      Updated
    &lt;/div&gt;
  &lt;/div&gt;

  &lt;!-- Add-to-Playlist Floating Modal --&gt;
  &lt;div id=&quot;playlistMenuModal&quot; onclick=&quot;closePlaylistMenu()&quot; class=&quot;fixed inset-0 z-50 hidden items-center justify-center bg-black/70 backdrop-blur-xs p-4&quot;&gt;
    &lt;div onclick=&quot;event.stopPropagation()&quot; class=&quot;w-full max-w-xs rounded-xl bg-[#282828] border border-white/10 p-4 shadow-2xl space-y-3&quot;&gt;
      &lt;div class=&quot;flex items-center justify-between&quot;&gt;
        &lt;h3 class=&quot;text-sm font-bold text-white&quot;&gt;Add to playlist&lt;/h3&gt;
        &lt;button type=&quot;button&quot; onclick=&quot;closePlaylistMenu()&quot; class=&quot;text-xs text-[#b3b3b3] hover:text-white&quot;&gt;✕&lt;/button&gt;
      &lt;/div&gt;
      &lt;p id=&quot;playlistMenuTrackName&quot; class=&quot;text-xs text-[#1ed760] truncate font-medium&quot;&gt;&lt;/p&gt;
      &lt;div id=&quot;playlistMenuOptions&quot; class=&quot;space-y-1.5 max-h-52 overflow-y-auto&quot;&gt;&lt;/div&gt;
      &lt;button type=&quot;button&quot; onclick=&quot;createPlaylistAndAdd()&quot; class=&quot;w-full py-2 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-bold text-white transition-colors&quot;&gt;
        + New Playlist with this Song
      &lt;/button&gt;
    &lt;/div&gt;
  &lt;/div&gt;

  &lt;!-- Import Whole Spotify Playlist Modal --&gt;
  &lt;div id=&quot;spotifyImportModal&quot; onclick=&quot;closeSpotifyImportModal()&quot; class=&quot;fixed inset-0 z-50 hidden items-center justify-center bg-black/80 backdrop-blur-sm p-4&quot;&gt;
    &lt;div onclick=&quot;event.stopPropagation()&quot; class=&quot;w-full max-w-xl rounded-2xl bg-[#181818] border border-white/15 p-5 sm:p-6 shadow-2xl space-y-5 max-h-[90vh] overflow-y-auto&quot;&gt;
      &lt;div class=&quot;flex items-start justify-between gap-3&quot;&gt;
        &lt;div&gt;
          &lt;span class=&quot;text-[11px] font-bold uppercase tracking-wider text-[#1ed760]&quot;&gt;Priyanshu Music Importer&lt;/span&gt;
          &lt;h2 class=&quot;text-xl font-extrabold text-white mt-0.5&quot;&gt;Import Whole Spotify Playlist&lt;/h2&gt;
        &lt;/div&gt;
        &lt;button type=&quot;button&quot; onclick=&quot;closeSpotifyImportModal()&quot; class=&quot;text-[#b3b3b3] hover:text-white p-1&quot;&gt;✕&lt;/button&gt;
      &lt;/div&gt;

      &lt;!-- Step 1: Paste Spotify Playlist URL &amp; Auto-Fetch Metadata via Spotify oEmbed --&gt;
      &lt;div class=&quot;rounded-xl bg-[#222222] border border-white/10 p-4 space-y-3&quot;&gt;
        &lt;label class=&quot;block text-xs font-bold text-white&quot;&gt;1. Paste Spotify Playlist URL (Auto-Fetches Title &amp;amp; Cover)&lt;/label&gt;
        &lt;div class=&quot;flex flex-col sm:flex-row gap-2&quot;&gt;
          &lt;input
            id=&quot;spotifyPlaylistUrlInput&quot;
            type=&quot;text&quot;
            placeholder=&quot;https://open.spotify.com/playlist/4jaUzRrC3OlwgtuNTTLZB5...&quot;
            class=&quot;flex-1 rounded-lg bg-[#121212] border border-white/15 focus:border-[#1ed760] px-3.5 py-2 text-xs sm:text-sm text-white placeholder-[#777] focus:outline-none&quot;
          /&gt;
          &lt;button
            type=&quot;button&quot;
            onclick=&quot;fetchSpotifyOEmbedMetadata()&quot;
            id=&quot;fetchSpotifyMetaBtn&quot;
            class=&quot;px-4 py-2 rounded-lg bg-[#1ed760] hover:bg-[#1fdf64] text-black text-xs font-extrabold shrink-0 transition-colors&quot;
          &gt;
            Fetch Playlist Info
          &lt;/button&gt;
        &lt;/div&gt;

        &lt;!-- Fetched Spotify Playlist Preview Card --&gt;
        &lt;div id=&quot;spotifyFetchedPreview&quot; class=&quot;hidden items-center gap-3 pt-2 border-t border-white/10&quot;&gt;
          &lt;img id=&quot;spotifyFetchedThumb&quot; src=&quot;&quot; alt=&quot;Playlist cover&quot; class=&quot;w-12 h-12 rounded-md object-cover bg-[#121212]&quot; /&gt;
          &lt;div class=&quot;min-w-0 flex-1&quot;&gt;
            &lt;p id=&quot;spotifyFetchedTitle&quot; class=&quot;text-sm font-bold text-white truncate&quot;&gt;Spotify Playlist&lt;/p&gt;
            &lt;p class=&quot;text-[11px] text-[#1ed760]&quot;&gt;Metadata fetched! Paste or load tracks below to play all on YouTube.&lt;/p&gt;
          &lt;/div&gt;
        &lt;/div&gt;
      &lt;/div&gt;

      &lt;!-- Step 2: Playlist Name &amp; Bulk Tracklist --&gt;
      &lt;form onsubmit=&quot;handleWholeSpotifyPlaylistImport(event)&quot; class=&quot;space-y-3.5&quot;&gt;
        &lt;div class=&quot;flex flex-wrap items-center justify-between gap-2&quot;&gt;
          &lt;div class=&quot;flex-1 min-w-[200px]&quot;&gt;
            &lt;label class=&quot;block text-xs font-semibold text-[#b3b3b3] mb-1&quot;&gt;Playlist Name&lt;/label&gt;
            &lt;input
              id=&quot;importedPlaylistNameInput&quot;
              type=&quot;text&quot;
              required
              value=&quot;Priyanshu&#39;s Spotify Import&quot;
              class=&quot;w-full rounded-lg bg-[#282828] border border-white/10 focus:border-[#1ed760] px-3.5 py-2 text-sm text-white focus:outline-none&quot;
            /&gt;
          &lt;/div&gt;
          &lt;div class=&quot;pt-5&quot;&gt;
            &lt;button
              type=&quot;button&quot;
              onclick=&quot;fillSampleSpotifyTracklist()&quot;
              class=&quot;px-3 py-2 rounded-lg bg-white/10 hover:bg-white/15 text-[#1ed760] text-xs font-bold transition-colors&quot;
            &gt;
              Load Sample 12-Song Tracklist
            &lt;/button&gt;
          &lt;/div&gt;
        &lt;/div&gt;

        &lt;div&gt;
          &lt;label class=&quot;block text-xs font-semibold text-[#b3b3b3] mb-1&quot;&gt;
            Tracks List (&lt;code class=&quot;text-white&quot;&gt;Song Name - Artist&lt;/code&gt;, one per line — each song auto-links to YouTube)
          &lt;/label&gt;
          &lt;textarea
            id=&quot;spotifyBulkTracksTextarea&quot;
            rows=&quot;6&quot;
            required
            placeholder=&quot;Kesariya - Arijit Singh&amp;#10;Chaleya - Arijit Singh, Shilpa Rao&amp;#10;Apna Bana Le - Arijit Singh&amp;#10;Blinding Lights - The Weeknd&amp;#10;Starboy - The Weeknd&amp;#10;Shape of You - Ed Sheeran&quot;
            class=&quot;w-full rounded-xl bg-[#282828] border border-white/10 focus:border-[#1ed760] p-3 text-xs text-white placeholder-[#777] focus:outline-none leading-relaxed&quot;
          &gt;&lt;/textarea&gt;
        &lt;/div&gt;

        &lt;div class=&quot;flex items-center justify-between gap-2 pt-2&quot;&gt;
          &lt;span class=&quot;text-[11px] text-[#b3b3b3]&quot;&gt;Saved locally to Priyanshu&#39;s Library&lt;/span&gt;
          &lt;div class=&quot;flex items-center gap-2&quot;&gt;
            &lt;button type=&quot;button&quot; onclick=&quot;closeSpotifyImportModal()&quot; class=&quot;px-4 py-2 rounded-full text-xs font-semibold text-[#b3b3b3] hover:text-white&quot;&gt;
              Cancel
            &lt;/button&gt;
            &lt;button type=&quot;submit&quot; class=&quot;px-5 py-2.5 rounded-full bg-[#1ed760] hover:bg-[#1fdf64] text-black text-xs font-extrabold shadow-lg transition-transform hover:scale-105&quot;&gt;
              Import &amp;amp; Play Whole Playlist
            &lt;/button&gt;
          &lt;/div&gt;
        &lt;/div&gt;
      &lt;/form&gt;
    &lt;/div&gt;
  &lt;/div&gt;

  &lt;script&gt;
    // =========================================================================
    // 1. BUILT-IN CATALOG OF 32 VERIFIED EMBED-FRIENDLY REAL YOUTUBE TRACKS
    // =========================================================================
    const DEFAULT_TRACKS = [
      // Bollywood &amp; Hindi Hits
      { id: &#39;t1&#39;, youtubeId: &#39;W1S9AbHpWFY&#39;, title: &#39;Kesariya (Full Song)&#39;, artist: &#39;Arijit Singh, Pritam&#39;, album: &#39;Brahmāstra&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 268, durationText: &#39;4:28&#39;, liked: true, synthFreq: 261.63 },
      { id: &#39;t2&#39;, youtubeId: &#39;VAdGW7QDJiU&#39;, title: &#39;Chaleya&#39;, artist: &#39;Arijit Singh, Shilpa Rao&#39;, album: &#39;Jawan&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 200, durationText: &#39;3:20&#39;, liked: true, synthFreq: 293.66 },
      { id: &#39;t3&#39;, youtubeId: &#39;Umqb9KENgmk&#39;, title: &#39;Tum Hi Ho&#39;, artist: &#39;Arijit Singh, Mithoon&#39;, album: &#39;Aashiqui 2&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 262, durationText: &#39;4:22&#39;, liked: true, synthFreq: 246.94 },
      { id: &#39;t4&#39;, youtubeId: &#39;ElZfdU54Cp8&#39;, title: &#39;Apna Bana Le&#39;, artist: &#39;Arijit Singh, Sachin-Jigar&#39;, album: &#39;Bhediya&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 261, durationText: &#39;4:21&#39;, liked: false, synthFreq: 277.18 },
      { id: &#39;t5&#39;, youtubeId: &#39;RLzC55ai0eo&#39;, title: &#39;Heeriye&#39;, artist: &#39;Jasleen Royal, Arijit Singh&#39;, album: &#39;Heeriye Single&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 194, durationText: &#39;3:14&#39;, liked: true, synthFreq: 329.63 },
      { id: &#39;t6&#39;, youtubeId: &#39;8sLS2gHLDbY&#39;, title: &#39;Phir Aur Kya Chahiye&#39;, artist: &#39;Arijit Singh, Sachin-Jigar&#39;, album: &#39;Zara Hatke Zara Bachke&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 266, durationText: &#39;4:26&#39;, liked: false, synthFreq: 261.63 },
      { id: &#39;t7&#39;, youtubeId: &#39;X47T275p2sA&#39;, title: &#39;Tere Vaaste&#39;, artist: &#39;Varun Jain, Sachin-Jigar&#39;, album: &#39;Zara Hatke Zara Bachke&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 189, durationText: &#39;3:09&#39;, liked: false, synthFreq: 311.13 },
      { id: &#39;t8&#39;, youtubeId: &#39;HrnrqYxYrbk&#39;, title: &#39;Satranga&#39;, artist: &#39;Arijit Singh, Shreyas Puranik&#39;, album: &#39;Animal&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 271, durationText: &#39;4:31&#39;, liked: false, synthFreq: 246.94 },
      { id: &#39;t9&#39;, youtubeId: &#39;Q33KBiDriJY&#39;, title: &#39;Ve Kamleya&#39;, artist: &#39;Arijit Singh, Shreya Ghoshal&#39;, album: &#39;Rocky Aur Rani&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 247, durationText: &#39;4:07&#39;, liked: false, synthFreq: 293.66 },
      { id: &#39;t10&#39;, youtubeId: &#39;Etkd-07gnxM&#39;, title: &#39;O Maahi&#39;, artist: &#39;Arijit Singh, Pritam&#39;, album: &#39;Dunki&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 233, durationText: &#39;3:53&#39;, liked: false, synthFreq: 261.63 },
      { id: &#39;t11&#39;, youtubeId: &#39;dDfV-oz9F94&#39;, title: &#39;Toh Phir Aao X Labon Ko (Synthwave)&#39;, artist: &#39;ROHAN&#39;, album: &#39;Bollywood Synthwave&#39;, genre: &#39;Bollywood&#39;, shelf: &#39;bollywood&#39;, duration: 352, durationText: &#39;5:52&#39;, liked: true, synthFreq: 220.00 },

      // Global Pop &amp; Hip-Hop
      { id: &#39;t12&#39;, youtubeId: &#39;XwxLwG2_Sxk&#39;, title: &#39;Blinding Lights&#39;, artist: &#39;The Weeknd&#39;, album: &#39;After Hours&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 202, durationText: &#39;3:22&#39;, liked: true, synthFreq: 293.66 },
      { id: &#39;t13&#39;, youtubeId: &#39;XXYlFuWEuKI&#39;, title: &#39;Save Your Tears&#39;, artist: &#39;The Weeknd&#39;, album: &#39;After Hours&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 215, durationText: &#39;3:35&#39;, liked: false, synthFreq: 261.63 },
      { id: &#39;t14&#39;, youtubeId: &#39;34Na4j8AVgA&#39;, title: &#39;Starboy&#39;, artist: &#39;The Weeknd, Daft Punk&#39;, album: &#39;Starboy&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 230, durationText: &#39;3:50&#39;, liked: true, synthFreq: 220.00 },
      { id: &#39;t15&#39;, youtubeId: &#39;liTfD88dbCo&#39;, title: &#39;Shape of You&#39;, artist: &#39;Ed Sheeran&#39;, album: &#39;÷ (Divide)&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 235, durationText: &#39;3:55&#39;, liked: false, synthFreq: 277.18 },
      { id: &#39;t16&#39;, youtubeId: &#39;z2_Lrg6rRks&#39;, title: &#39;Shivers&#39;, artist: &#39;Ed Sheeran&#39;, album: &#39;= (Equals)&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 207, durationText: &#39;3:27&#39;, liked: false, synthFreq: 329.63 },
      { id: &#39;t17&#39;, youtubeId: &#39;2Vv-BfVoq4g&#39;, title: &#39;Perfect&#39;, artist: &#39;Ed Sheeran&#39;, album: &#39;÷ (Divide)&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 263, durationText: &#39;4:23&#39;, liked: false, synthFreq: 207.65 },
      { id: &#39;t18&#39;, youtubeId: &#39;qdpXxGPqW-Y&#39;, title: &#39;Faded&#39;, artist: &#39;Alan Walker&#39;, album: &#39;Different World&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 212, durationText: &#39;3:32&#39;, liked: true, synthFreq: 246.94 },
      { id: &#39;t19&#39;, youtubeId: &#39;1-xGerv5FOk&#39;, title: &#39;Alone&#39;, artist: &#39;Alan Walker&#39;, album: &#39;Different World&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 161, durationText: &#39;2:41&#39;, liked: false, synthFreq: 293.66 },
      { id: &#39;t20&#39;, youtubeId: &#39;qHDJSRlNhVs&#39;, title: &#39;The Spectre&#39;, artist: &#39;Alan Walker&#39;, album: &#39;Different World&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 194, durationText: &#39;3:14&#39;, liked: false, synthFreq: 261.63 },
      { id: &#39;t21&#39;, youtubeId: &#39;7wtfhZwyrcc&#39;, title: &#39;Believer&#39;, artist: &#39;Imagine Dragons&#39;, album: &#39;Evolve&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 204, durationText: &#39;3:24&#39;, liked: false, synthFreq: 233.08 },
      { id: &#39;t22&#39;, youtubeId: &#39;TO-_3tck2tg&#39;, title: &#39;Bones&#39;, artist: &#39;Imagine Dragons&#39;, album: &#39;Mercury&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 165, durationText: &#39;2:45&#39;, liked: false, synthFreq: 261.63 },
      { id: &#39;t23&#39;, youtubeId: &#39;TUVcZfQe-Kw&#39;, title: &#39;Levitating&#39;, artist: &#39;Dua Lipa&#39;, album: &#39;Future Nostalgia&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 203, durationText: &#39;3:23&#39;, liked: false, synthFreq: 246.94 },
      { id: &#39;t24&#39;, youtubeId: &#39;kTJczUoc26U&#39;, title: &#39;STAY&#39;, artist: &#39;The Kid LAROI, Justin Bieber&#39;, album: &#39;F*CK LOVE 3&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 141, durationText: &#39;2:21&#39;, liked: false, synthFreq: 277.18 },
      { id: &#39;t25&#39;, youtubeId: &#39;mRD0-GxqHVo&#39;, title: &#39;Heat Waves&#39;, artist: &#39;Glass Animals&#39;, album: &#39;Dreamland&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 238, durationText: &#39;3:58&#39;, liked: false, synthFreq: 246.94 },
      { id: &#39;t26&#39;, youtubeId: &#39;wXhTHyIgQ_U&#39;, title: &#39;Circles&#39;, artist: &#39;Post Malone&#39;, album: &quot;Hollywood&#39;s Bleeding&quot;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 215, durationText: &#39;3:35&#39;, liked: false, synthFreq: 261.63 },
      { id: &#39;t27&#39;, youtubeId: &#39;S9bCLpwzSC0&#39;, title: &#39;Mockingbird&#39;, artist: &#39;Eminem&#39;, album: &#39;Encore&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 250, durationText: &#39;4:10&#39;, liked: false, synthFreq: 220.00 },
      { id: &#39;t28&#39;, youtubeId: &#39;_Yhyp-_hX2s&#39;, title: &#39;Lose Yourself&#39;, artist: &#39;Eminem&#39;, album: &#39;8 Mile Soundtrack&#39;, genre: &#39;Global Pop&#39;, shelf: &#39;global&#39;, duration: 326, durationText: &#39;5:26&#39;, liked: false, synthFreq: 293.66 },

      // Chill Lo-Fi &amp; Synthwave
      { id: &#39;t29&#39;, youtubeId: &#39;3nQNiWdeH2Q&#39;, title: &#39;Heroes Tonight (feat. Johnning)&#39;, artist: &#39;Janji · NCS&#39;, album: &#39;NCS: Infinity&#39;, genre: &#39;Lo-Fi &amp; Synth&#39;, shelf: &#39;lofi&#39;, duration: 208, durationText: &#39;3:28&#39;, liked: false, synthFreq: 261.63 },
      { id: &#39;t30&#39;, youtubeId: &#39;CLeZyIID9Bo&#39;, title: &#39;Chill Lofi Mix (Lunch Break)&#39;, artist: &#39;Settle, Sutton&#39;, album: &#39;Lofi Sessions&#39;, genre: &#39;Lo-Fi &amp; Synth&#39;, shelf: &#39;lofi&#39;, duration: 225, durationText: &#39;3:45&#39;, liked: false, synthFreq: 220.00 },
      { id: &#39;t31&#39;, youtubeId: &#39;n61ULEU7CO0&#39;, title: &#39;Best of Lofi Hip Hop&#39;, artist: &#39;Lofi Girl&#39;, album: &#39;Beats to Relax&#39;, genre: &#39;Lo-Fi &amp; Synth&#39;, shelf: &#39;lofi&#39;, duration: 250, durationText: &#39;4:10&#39;, liked: false, synthFreq: 196.00 },
      { id: &#39;t32&#39;, youtubeId: &#39;0QKQlf8r7ls&#39;, title: &quot;Back To The 80&#39;s (Synthetic Nights)&quot;, artist: &quot;Marvel83&#39;&quot;, album: &#39;Outrun Classics&#39;, genre: &#39;Lo-Fi &amp; Synth&#39;, shelf: &#39;lofi&#39;, duration: 330, durationText: &#39;5:30&#39;, liked: false, synthFreq: 246.94 }
    ];

    const POPULAR_ARTISTS = [
      { name: &#39;Arijit Singh&#39;, role: &#39;Bollywood Icon&#39;, coverId: &#39;W1S9AbHpWFY&#39;, query: &#39;Arijit Singh Best Songs&#39; },
      { name: &#39;The Weeknd&#39;, role: &#39;Global R&amp;B / Pop&#39;, coverId: &#39;XwxLwG2_Sxk&#39;, query: &#39;The Weeknd Hits&#39; },
      { name: &#39;Ed Sheeran&#39;, role: &#39;Acoustic &amp; Pop&#39;, coverId: &#39;liTfD88dbCo&#39;, query: &#39;Ed Sheeran Best Songs&#39; },
      { name: &#39;Alan Walker&#39;, role: &#39;Electronic / EDM&#39;, coverId: &#39;qdpXxGPqW-Y&#39;, query: &#39;Alan Walker Mix&#39; },
      { name: &#39;Eminem&#39;, role: &#39;Hip-Hop Legend&#39;, coverId: &#39;S9bCLpwzSC0&#39;, query: &#39;Eminem Greatest Hits&#39; },
      { name: &#39;Imagine Dragons&#39;, role: &#39;Alt Rock / Pop&#39;, coverId: &#39;7wtfhZwyrcc&#39;, query: &#39;Imagine Dragons Hits&#39; }
    ];

    // =========================================================================
    // 2. PERSISTENT STATE &amp; LOCAL STORAGE
    // =========================================================================
    const STORAGE_KEY_TRACKS = &#39;priyanshu_music_tracks_v1&#39;;
    const STORAGE_KEY_PLAYLISTS = &#39;priyanshu_music_playlists_v1&#39;;
    const STORAGE_KEY_YT_API = &#39;priyanshu_music_yt_api_key&#39;;

    function loadSavedTracks() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY_TRACKS);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) &amp;&amp; parsed.length &gt; 0) return parsed;
        }
      } catch (e) {}
      return [...DEFAULT_TRACKS];
    }

    function loadSavedPlaylists() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY_PLAYLISTS);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) &amp;&amp; parsed.length &gt; 0) return parsed;
        }
      } catch (e) {}
      return [
        {
          id: &#39;pl-priyanshu-1&#39;,
          name: &quot;Priyanshu&#39;s Bollywood Favorites&quot;,
          trackIds: [&#39;t1&#39;, &#39;t2&#39;, &#39;t3&#39;, &#39;t4&#39;, &#39;t5&#39;, &#39;t8&#39;, &#39;t9&#39;, &#39;t10&#39;],
          coverUrl: &#39;https://i.ytimg.com/vi/W1S9AbHpWFY/hqdefault.jpg&#39;,
          isSpotifyImport: false
        },
        {
          id: &#39;pl-priyanshu-2&#39;,
          name: &#39;Global Pop &amp; Late Night Drive&#39;,
          trackIds: [&#39;t12&#39;, &#39;t13&#39;, &#39;t14&#39;, &#39;t15&#39;, &#39;t18&#39;, &#39;t21&#39;, &#39;t23&#39;, &#39;t24&#39;],
          coverUrl: &#39;https://i.ytimg.com/vi/XwxLwG2_Sxk/hqdefault.jpg&#39;,
          isSpotifyImport: false
        }
      ];
    }

    const TRACKS = loadSavedTracks();
    const isLocalFileProtocol = window.location.protocol === &#39;file:&#39;;

    const state = {
      currentTrackIndex: 0,
      isPlaying: false,
      currentTime: 0,
      volume: 80,
      isMuted: false,
      shuffle: false,
      repeat: false,
      selectedGenre: &#39;All&#39;,
      pendingPlaylistTrackId: null,
      selectedDetailPlaylistId: null,
      videoMinimized: false,
      useStudioSynthFallback: isLocalFileProtocol,
      userPlaylists: loadSavedPlaylists(),
      ytApiKey: localStorage.getItem(STORAGE_KEY_YT_API) || &#39;&#39;
    };

    function persistLibraryData() {
      try {
        localStorage.setItem(STORAGE_KEY_TRACKS, JSON.stringify(TRACKS));
        localStorage.setItem(STORAGE_KEY_PLAYLISTS, JSON.stringify(state.userPlaylists));
      } catch (e) {}
    }

    // =========================================================================
    // 3. STUDIO AUDIO FALLBACK ENGINE (FOR OFFLINE / FILE:// SANDBOXES)
    // =========================================================================
    let audioCtx = null;
    let masterGain = null;
    let synthInterval = null;
    let stepIndex = 0;

    function initStudioAudio() {
      if (!audioCtx) {
        const AudioContextClass = window.AudioContext || window.webkitAudioContext;
        audioCtx = new AudioContextClass();
        masterGain = audioCtx.createGain();
        masterGain.gain.value = state.isMuted ? 0 : (state.volume / 100) * 0.14;
        masterGain.connect(audioCtx.destination);
      }
      if (audioCtx.state === &#39;suspended&#39;) {
        audioCtx.resume();
      }
    }

    function startStudioSynthLoop() {
      stopStudioSynthLoop();
      if (!state.useStudioSynthFallback) return;
      initStudioAudio();
      const track = TRACKS[state.currentTrackIndex];
      const baseFreq = track.synthFreq || 261.63;
      const chordRatios = [1, 1.25, 1.5, 1.875];
      stepIndex = 0;

      synthInterval = setInterval(() =&gt; {
        if (!state.isPlaying || !audioCtx || !state.useStudioSynthFallback) return;
        const now = audioCtx.currentTime;
        const ratio = chordRatios[stepIndex % chordRatios.length];
        const osc = audioCtx.createOscillator();
        const noteGain = audioCtx.createGain();
        osc.type = stepIndex % 2 === 0 ? &#39;triangle&#39; : &#39;sine&#39;;
        osc.frequency.setValueAtTime(baseFreq * ratio, now);
        noteGain.gain.setValueAtTime(0.001, now);
        noteGain.gain.exponentialRampToValueAtTime(0.18, now + 0.04);
        noteGain.gain.exponentialRampToValueAtTime(0.001, now + 0.36);
        osc.connect(noteGain);
        noteGain.connect(masterGain);
        osc.start(now);
        osc.stop(now + 0.38);
        stepIndex++;
      }, 420);
    }

    function stopStudioSynthLoop() {
      if (synthInterval) {
        clearInterval(synthInterval);
        synthInterval = null;
      }
    }

    function toggleAudioEngine() {
      state.useStudioSynthFallback = !state.useStudioSynthFallback;
      const btn = document.getElementById(&#39;audioEngineBtn&#39;);
      const badge = document.getElementById(&#39;playbackSourceBadge&#39;);
      if (state.useStudioSynthFallback) {
        btn.textContent = &#39;Player: Offline Studio Synth&#39;;
        badge.textContent = &#39;Studio Synth&#39;;
        if (state.isPlaying) startStudioSynthLoop();
        showToast(&#39;Switched to Offline Studio Synth Audio&#39;);
      } else {
        btn.textContent = &#39;Player: YouTube Embed&#39;;
        badge.textContent = &#39;YouTube Embed&#39;;
        stopStudioSynthLoop();
        if (state.isPlaying) loadTrackIntoYouTubeIframe(TRACKS[state.currentTrackIndex], true);
        showToast(&#39;Switched to Direct YouTube Embed Player&#39;);
      }
    }

    // =========================================================================
    // 4. DIRECT ON-PAGE YOUTUBE EMBED PLAYER &amp; SEARCH INTEGRATION
    // =========================================================================
    function postYouTubeCommand(func, args = []) {
      const iframe = document.getElementById(&#39;ytDirectIframe&#39;);
      if (!iframe || !iframe.contentWindow) return;
      iframe.contentWindow.postMessage(
        JSON.stringify({
          event: &#39;command&#39;,
          func: func,
          args: args
        }),
        &#39;*&#39;
      );
    }

    function loadTrackIntoYouTubeIframe(track, autoplay = true) {
      const iframe = document.getElementById(&#39;ytDirectIframe&#39;);
      if (!iframe) return;

      const autoParam = autoplay ? &#39;1&#39; : &#39;0&#39;;
      if (track.youtubeSearchQuery &amp;&amp; !track.youtubeId) {
        // Embed YouTube&#39;s built-in search playlist player directly inside Priyanshu Music!
        const encoded = encodeURIComponent(`${track.youtubeSearchQuery} official audio`);
        iframe.src = `https://www.youtube.com/embed?listType=search&amp;list=${encoded}&amp;autoplay=${autoParam}&amp;enablejsapi=1&amp;rel=0&amp;modestbranding=1&amp;playsinline=1`;
      } else {
        const vid = track.youtubeId || &#39;W1S9AbHpWFY&#39;;
        iframe.src = `https://www.youtube.com/embed/${vid}?autoplay=${autoParam}&amp;enablejsapi=1&amp;rel=0&amp;modestbranding=1&amp;playsinline=1`;
      }

      // Ensure right video panel is visible on desktop when playing
      const rightPanel = document.getElementById(&#39;rightVideoPanel&#39;);
      if (window.innerWidth &gt;= 1024) {
        rightPanel.classList.remove(&#39;hidden&#39;);
        rightPanel.classList.add(&#39;flex&#39;);
      }
    }

    function playTrackById(trackId) {
      const idx = TRACKS.findIndex((t) =&gt; t.id === trackId);
      if (idx === -1) return;

      state.currentTrackIndex = idx;
      state.currentTime = 0;
      state.isPlaying = true;

      const track = TRACKS[idx];
      if (!state.useStudioSynthFallback) {
        loadTrackIntoYouTubeIframe(track, true);
      } else {
        startStudioSynthLoop();
      }

      updatePlayerUI();
    }

    function togglePlayPause() {
      state.isPlaying = !state.isPlaying;
      if (state.useStudioSynthFallback) {
        if (state.isPlaying) startStudioSynthLoop();
        else stopStudioSynthLoop();
      } else {
        postYouTubeCommand(state.isPlaying ? &#39;playVideo&#39; : &#39;pauseVideo&#39;);
      }
      updatePlayerUI();
    }

    function nextTrack() {
      if (state.shuffle) {
        state.currentTrackIndex = Math.floor(Math.random() * TRACKS.length);
      } else {
        state.currentTrackIndex = (state.currentTrackIndex + 1) % TRACKS.length;
      }
      playTrackById(TRACKS[state.currentTrackIndex].id);
    }

    function prevTrack() {
      if (state.currentTime &gt; 4) {
        handleSeek(0);
        return;
      }
      state.currentTrackIndex = (state.currentTrackIndex - 1 + TRACKS.length) % TRACKS.length;
      playTrackById(TRACKS[state.currentTrackIndex].id);
    }

    function handleSeek(val) {
      state.currentTime = parseFloat(val);
      if (!state.useStudioSynthFallback) {
        postYouTubeCommand(&#39;seekTo&#39;, [state.currentTime, true]);
      }
      updateProgressUI();
    }

    function handleVolumeChange(val) {
      state.volume = parseInt(val, 10);
      state.isMuted = state.volume === 0;
      if (!state.useStudioSynthFallback) {
        postYouTubeCommand(&#39;setVolume&#39;, [state.isMuted ? 0 : state.volume]);
      }
      if (masterGain &amp;&amp; audioCtx) {
        masterGain.gain.setTargetAtTime(state.isMuted ? 0 : (state.volume / 100) * 0.14, audioCtx.currentTime, 0.02);
      }
      updateVolumeUI();
    }

    function toggleMute() {
      state.isMuted = !state.isMuted;
      if (!state.useStudioSynthFallback) {
        postYouTubeCommand(state.isMuted ? &#39;mute&#39; : &#39;unMute&#39;);
      }
      if (masterGain &amp;&amp; audioCtx) {
        masterGain.gain.setTargetAtTime(state.isMuted ? 0 : (state.volume / 100) * 0.14, audioCtx.currentTime, 0.02);
      }
      updateVolumeUI();
    }

    function toggleShuffle() {
      state.shuffle = !state.shuffle;
      document.getElementById(&#39;shuffleBtn&#39;).classList.toggle(&#39;text-[#1ed760]&#39;, state.shuffle);
      document.getElementById(&#39;shuffleBtn&#39;).classList.toggle(&#39;text-[#b3b3b3]&#39;, !state.shuffle);
      showToast(state.shuffle ? &#39;Shuffle on&#39; : &#39;Shuffle off&#39;);
    }

    function toggleRepeat() {
      state.repeat = !state.repeat;
      document.getElementById(&#39;repeatBtn&#39;).classList.toggle(&#39;text-[#1ed760]&#39;, state.repeat);
      document.getElementById(&#39;repeatBtn&#39;).classList.toggle(&#39;text-[#b3b3b3]&#39;, !state.repeat);
      showToast(state.repeat ? &#39;Repeat track on&#39; : &#39;Repeat off&#39;);
    }

    // Simulated progress clock when playing
    setInterval(() =&gt; {
      if (!state.isPlaying) return;
      const track = TRACKS[state.currentTrackIndex];
      state.currentTime += 0.5;
      if (state.currentTime &gt;= (track.duration || 210)) {
        if (state.repeat) {
          state.currentTime = 0;
          handleSeek(0);
        } else {
          nextTrack();
        }
      } else {
        updateProgressUI();
      }
    }, 500);

    // =========================================================================
    // 5. LIVE YOUTUBE SEARCH &amp; PLAYBACK DIRECTLY ON THIS PAGE
    // =========================================================================
    function handleSearchInput(rawQuery) {
      const trimmed = rawQuery.trim();
      const q = trimmed.toLowerCase();
      document.getElementById(&#39;clearSearchBtn&#39;).classList.toggle(&#39;hidden&#39;, q.length === 0);

      // Switch to Search tab automatically when user starts typing
      if (trimmed.length &gt; 0) {
        const searchSec = document.getElementById(&#39;view-search&#39;);
        if (searchSec.classList.contains(&#39;hidden&#39;)) {
          navigateTo(&#39;search&#39;, false);
        }
      }

      const liveBanner = document.getElementById(&#39;liveYouTubeSearchBanner&#39;);
      const browseEl = document.getElementById(&#39;searchBrowseCategories&#39;);
      const resultsEl = document.getElementById(&#39;searchResultsContainer&#39;);

      if (!q) {
        liveBanner.classList.add(&#39;hidden&#39;);
        browseEl.classList.remove(&#39;hidden&#39;);
        resultsEl.classList.add(&#39;hidden&#39;);
        return;
      }

      document.getElementById(&#39;liveSearchQueryText&#39;).textContent = trimmed;
      liveBanner.classList.remove(&#39;hidden&#39;);
      browseEl.classList.add(&#39;hidden&#39;);
      resultsEl.classList.remove(&#39;hidden&#39;);

      const matchedTracks = TRACKS.filter(
        (t) =&gt;
          t.title.toLowerCase().includes(q) ||
          t.artist.toLowerCase().includes(q) ||
          t.album.toLowerCase().includes(q) ||
          t.genre.toLowerCase().includes(q)
      );

      document.getElementById(&#39;searchTracksBlock&#39;).classList.toggle(&#39;hidden&#39;, matchedTracks.length === 0);
      document.getElementById(&#39;searchTracksList&#39;).innerHTML = matchedTracks
        .map(
          (t) =&gt; `
          &lt;div onclick=&quot;playTrackById(&#39;${t.id}&#39;)&quot; class=&quot;flex items-center justify-between gap-3 px-4 py-2.5 hover:bg-white/10 cursor-pointer transition-colors&quot;&gt;
            &lt;div class=&quot;flex items-center gap-3 min-w-0&quot;&gt;
              &lt;img src=&quot;${getTrackCover(t)}&quot; alt=&quot;${t.title}&quot; class=&quot;w-10 h-10 rounded shrink-0 object-cover bg-[#282828]&quot; /&gt;
              &lt;div class=&quot;min-w-0&quot;&gt;
                &lt;p class=&quot;text-sm font-semibold text-white truncate&quot;&gt;${t.title}&lt;/p&gt;
                &lt;p class=&quot;text-xs text-[#b3b3b3] truncate&quot;&gt;${t.artist} · ${t.album}&lt;/p&gt;
              &lt;/div&gt;
            &lt;/div&gt;
            &lt;div class=&quot;flex items-center gap-3 shrink-0&quot;&gt;
              &lt;button type=&quot;button&quot; onclick=&quot;toggleTrackLikeById(&#39;${t.id}&#39;, event)&quot; class=&quot;${t.liked ? &#39;text-[#1ed760]&#39; : &#39;text-[#b3b3b3]&#39;} hover:scale-110 transition-transform&quot;&gt;♥&lt;/button&gt;
              &lt;span class=&quot;px-2.5 py-1 rounded-full bg-[#1ed760] text-black text-[11px] font-bold&quot;&gt;▶ Play&lt;/span&gt;
            &lt;/div&gt;
          &lt;/div&gt;
        `
        )
        .join(&#39;&#39;);
    }

    function handleSearchSubmit(event) {
      event.preventDefault();
      playLiveYouTubeSearchQuery();
    }

    async function playLiveYouTubeSearchQuery(overrideQuery = null) {
      const raw = overrideQuery !== null ? overrideQuery : document.getElementById(&#39;searchInput&#39;).value.trim();
      if (!raw) {
        navigateTo(&#39;search&#39;);
        return;
      }

      // Check if an optional YouTube Data API v3 key is configured
      if (state.ytApiKey) {
        try {
          const apiUrl = `https://www.googleapis.com/youtube/v3/search?part=snippet&amp;type=video&amp;videoEmbeddable=true&amp;maxResults=1&amp;q=${encodeURIComponent(raw + &#39; official audio&#39;)}&amp;key=${encodeURIComponent(state.ytApiKey)}`;
          const res = await fetch(apiUrl);
          if (res.ok) {
            const data = await res.json();
            if (data.items &amp;&amp; data.items[0]) {
              const item = data.items[0];
              const apiTrack = {
                id: `yt-api-${Date.now()}`,
                youtubeId: item.id.videoId,
                title: item.snippet.title,
                artist: item.snippet.channelTitle,
                album: &#39;YouTube Search&#39;,
                genre: &#39;Global Pop&#39;,
                shelf: &#39;global&#39;,
                duration: 220,
                durationText: &#39;3:40&#39;,
                liked: false,
                synthFreq: 261.63
              };
              TRACKS.unshift(apiTrack);
              persistLibraryData();
              playTrackById(apiTrack.id);
              showToast(`Playing &quot;${apiTrack.title}&quot; via YouTube API`);
              return;
            }
          }
        } catch (err) {
          console.warn(&#39;YouTube API search fallback to native embed search:&#39;, err);
        }
      }

      // Default Zero-Key Live YouTube Search Embed directly on this page!
      const liveTrack = {
        id: `yt-search-${Date.now()}`,
        youtubeId: &#39;&#39;,
        youtubeSearchQuery: raw,
        title: raw,
        artist: &#39;YouTube Live Search Stream&#39;,
        album: &#39;Priyanshu Music Search&#39;,
        genre: &#39;Global Pop&#39;,
        shelf: &#39;global&#39;,
        duration: 240,
        durationText: &#39;4:00&#39;,
        liked: false,
        synthFreq: 261.63
      };

      TRACKS.unshift(liveTrack);
      persistLibraryData();
      state.useStudioSynthFallback = false;
      playTrackById(liveTrack.id);

      // Open the YouTube Video Drawer automatically so the user can see and control the live YouTube stream
      const rightPanel = document.getElementById(&#39;rightVideoPanel&#39;);
      rightPanel.classList.remove(&#39;hidden&#39;);
      rightPanel.classList.add(&#39;flex&#39;);
      showToast(`Playing &quot;${raw}&quot; on YouTube inside Priyanshu Music`);
    }

    function quickSearchAndPlay(query) {
      const input = document.getElementById(&#39;searchInput&#39;);
      input.value = query;
      handleSearchInput(query);
      playLiveYouTubeSearchQuery(query);
    }

    function clearSearch() {
      const input = document.getElementById(&#39;searchInput&#39;);
      input.value = &#39;&#39;;
      handleSearchInput(&#39;&#39;);
      input.focus();
    }

    function saveYtApiKey() {
      const val = document.getElementById(&#39;ytApiKeyInput&#39;).value.trim();
      state.ytApiKey = val;
      localStorage.setItem(STORAGE_KEY_YT_API, val);
      showToast(val ? &#39;YouTube Data API v3 key saved&#39; : &#39;YouTube API key cleared&#39;);
    }

    // =========================================================================
    // 6. IMPORT WHOLE SPOTIFY PLAYLIST (OEMBED METADATA + BULK TRACKLIST)
    // =========================================================================
    let fetchedSpotifyCover = &#39;&#39;;

    function openSpotifyImportModal() {
      const modal = document.getElementById(&#39;spotifyImportModal&#39;);
      modal.classList.remove(&#39;hidden&#39;);
      modal.classList.add(&#39;flex&#39;);
    }

    function closeSpotifyImportModal() {
      const modal = document.getElementById(&#39;spotifyImportModal&#39;);
      modal.classList.add(&#39;hidden&#39;);
      modal.classList.remove(&#39;flex&#39;);
    }

    async function fetchSpotifyOEmbedMetadata() {
      const urlInput = document.getElementById(&#39;spotifyPlaylistUrlInput&#39;).value.trim();
      if (!urlInput) {
        showToast(&#39;Paste a Spotify playlist URL first&#39;);
        return;
      }

      const btn = document.getElementById(&#39;fetchSpotifyMetaBtn&#39;);
      btn.textContent = &#39;Fetching...&#39;;
      btn.disabled = true;

      try {
        // Spotify&#39;s public oEmbed endpoint returns playlist title &amp; thumbnail cover art
        const oembedUrl = `https://open.spotify.com/oembed?url=${encodeURIComponent(urlInput)}`;
        const response = await fetch(oembedUrl);
        if (!response.ok) throw new Error(&#39;oEmbed fetch failed&#39;);
        const data = await response.json();

        const title = data.title || &#39;Imported Spotify Playlist&#39;;
        fetchedSpotifyCover = data.thumbnail_url || &#39;&#39;;

        document.getElementById(&#39;importedPlaylistNameInput&#39;).value = title;
        const preview = document.getElementById(&#39;spotifyFetchedPreview&#39;);
        preview.classList.remove(&#39;hidden&#39;);
        preview.classList.add(&#39;flex&#39;);
        document.getElementById(&#39;spotifyFetchedTitle&#39;).textContent = title;
        if (fetchedSpotifyCover) {
          document.getElementById(&#39;spotifyFetchedThumb&#39;).src = fetchedSpotifyCover;
        }
        showToast(`Fetched Spotify playlist &quot;${title}&quot;!`);
      } catch (err) {
        showToast(&#39;Could not auto-fetch URL metadata — enter playlist name &amp; tracks below&#39;);
      } finally {
        btn.textContent = &#39;Fetch Playlist Info&#39;;
        btn.disabled = false;
      }
    }

    function fillSampleSpotifyTracklist() {
      document.getElementById(&#39;spotifyBulkTracksTextarea&#39;).value = [
        &#39;Kesariya - Arijit Singh, Pritam&#39;,
        &#39;Chaleya - Arijit Singh, Shilpa Rao&#39;,
        &#39;Apna Bana Le - Arijit Singh&#39;,
        &#39;Heeriye - Jasleen Royal, Arijit Singh&#39;,
        &#39;Satranga - Arijit Singh&#39;,
        &#39;Blinding Lights - The Weeknd&#39;,
        &#39;Starboy - The Weeknd, Daft Punk&#39;,
        &#39;Save Your Tears - The Weeknd&#39;,
        &#39;Shape of You - Ed Sheeran&#39;,
        &#39;Faded - Alan Walker&#39;,
        &#39;Levitating - Dua Lipa&#39;,
        &#39;Heat Waves - Glass Animals&#39;
      ].join(&#39;\n&#39;);
      showToast(&#39;Loaded 12 popular Spotify tracks ready to import&#39;);
    }

    function handleWholeSpotifyPlaylistImport(event) {
      event.preventDefault();
      const playlistName = document.getElementById(&#39;importedPlaylistNameInput&#39;).value.trim() || &quot;Priyanshu&#39;s Spotify Playlist&quot;;
      const lines = document
        .getElementById(&#39;spotifyBulkTracksTextarea&#39;)
        .value.split(&#39;\n&#39;)
        .map((line) =&gt; line.trim())
        .filter(Boolean);

      if (lines.length === 0) return;

      const importedTrackIds = [];

      lines.forEach((line, index) =&gt; {
        // Support &quot;Song - Artist&quot; or CSV-like &quot;Song, Artist&quot;
        const parts = line.includes(&#39; - &#39;) ? line.split(&#39; - &#39;) : line.split(&#39;,&#39;);
        const title = (parts[0] || `Track ${index + 1}`).trim();
        const artist = (parts.slice(1).join(&#39; &#39;) || &#39;Spotify Artist&#39;).trim();

        // Match against existing catalog first for instant verified YouTube video ID
        const existingMatch = TRACKS.find(
          (t) =&gt;
            t.title.toLowerCase().includes(title.toLowerCase()) ||
            (title.length &gt; 4 &amp;&amp; title.toLowerCase().includes(t.title.toLowerCase()))
        );

        if (existingMatch) {
          importedTrackIds.push(existingMatch.id);
        } else {
          // Otherwise create a track linked directly to YouTube&#39;s search player for &quot;Song + Artist&quot;
          const newTrack = {
            id: `sp-imp-${Date.now()}-${index}`,
            youtubeId: &#39;&#39;,
            youtubeSearchQuery: `${title} ${artist}`,
            title,
            artist,
            album: playlistName,
            genre: &#39;Global Pop&#39;,
            shelf: &#39;global&#39;,
            duration: 215,
            durationText: &#39;3:35&#39;,
            liked: false,
            synthFreq: 261.63
          };
          TRACKS.unshift(newTrack);
          importedTrackIds.push(newTrack.id);
        }
      });

      const firstTrack = TRACKS.find((t) =&gt; t.id === importedTrackIds[0]) || TRACKS[0];
      const newPlaylist = {
        id: `pl-sp-${Date.now()}`,
        name: playlistName,
        trackIds: importedTrackIds,
        coverUrl: fetchedSpotifyCover || getTrackCover(firstTrack),
        isSpotifyImport: true
      };

      state.userPlaylists.unshift(newPlaylist);
      fetchedSpotifyCover = &#39;&#39;;
      persistLibraryData();

      renderHomeShelves();
      renderLibrary();
      closeSpotifyImportModal();
      document.getElementById(&#39;spotifyBulkTracksTextarea&#39;).value = &#39;&#39;;

      // Open the newly imported playlist in Library &amp; start playing it immediately!
      openPlaylistDetail(newPlaylist.id);
      if (importedTrackIds[0]) {
        playTrackById(importedTrackIds[0]);
      }
      showToast(`Imported ${importedTrackIds.length} songs into &quot;${playlistName}&quot;!`);
    }

    // =========================================================================
    // 7. LIBRARY, LIKES &amp; PLAYLIST DETAIL HELPERS
    // =========================================================================
    function toggleCurrentTrackLike() {
      const track = TRACKS[state.currentTrackIndex];
      track.liked = !track.liked;
      persistLibraryData();
      updatePlayerUI();
      renderLibrary();
      renderFullCatalogTable();
      showToast(track.liked ? &#39;Added to Liked Songs&#39; : &#39;Removed from Liked Songs&#39;);
    }

    function toggleTrackLikeById(trackId, event) {
      if (event) event.stopPropagation();
      const track = TRACKS.find((t) =&gt; t.id === trackId);
      if (!track) return;
      track.liked = !track.liked;
      persistLibraryData();
      updatePlayerUI();
      renderLibrary();
      renderFullCatalogTable();
      showToast(track.liked ? &#39;Added to Liked Songs&#39; : &#39;Removed from Liked Songs&#39;);
    }

    function createEmptyPlaylist() {
      const count = state.userPlaylists.length + 1;
      const newPl = {
        id: `pl-custom-${Date.now()}`,
        name: `Priyanshu Mix #${count}`,
        trackIds: [TRACKS[0].id, TRACKS[11].id],
        coverUrl: getTrackCover(TRACKS[0]),
        isSpotifyImport: false
      };
      state.userPlaylists.unshift(newPl);
      persistLibraryData();
      renderHomeShelves();
      renderLibrary();
      navigateTo(&#39;library&#39;);
      openPlaylistDetail(newPl.id);
      showToast(`Created &quot;${newPl.name}&quot;`);
    }

    function openPlaylistDetail(playlistId) {
      navigateTo(&#39;library&#39;);
      const pl = state.userPlaylists.find((p) =&gt; p.id === playlistId);
      if (!pl) return;
      state.selectedDetailPlaylistId = playlistId;

      const box = document.getElementById(&#39;selectedPlaylistDetail&#39;);
      box.classList.remove(&#39;hidden&#39;);
      document.getElementById(&#39;detailPlCover&#39;).src = pl.coverUrl || getTrackCover(TRACKS[0]);
      document.getElementById(&#39;detailPlTitle&#39;).textContent = pl.name;
      document.getElementById(&#39;detailPlMeta&#39;).textContent = `${pl.trackIds.length} songs · ${pl.isSpotifyImport ? &#39;Imported from Spotify&#39; : &#39;Priyanshu Music Playlist&#39;}`;

      const tracks = pl.trackIds.map((id) =&gt; TRACKS.find((t) =&gt; t.id === id)).filter(Boolean);
      document.getElementById(&#39;detailPlTracksList&#39;).innerHTML = tracks
        .map(
          (t, idx) =&gt; `
          &lt;div onclick=&quot;playTrackById(&#39;${t.id}&#39;)&quot; class=&quot;flex items-center justify-between gap-3 py-2.5 px-2 hover:bg-white/5 rounded-lg cursor-pointer transition-colors&quot;&gt;
            &lt;div class=&quot;flex items-center gap-3 min-w-0&quot;&gt;
              &lt;span class=&quot;w-5 text-xs text-[#b3b3b3] text-right&quot;&gt;${idx + 1}&lt;/span&gt;
              &lt;img src=&quot;${getTrackCover(t)}&quot; alt=&quot;${t.title}&quot; class=&quot;w-9 h-9 rounded object-cover bg-[#282828] shrink-0&quot; /&gt;
              &lt;div class=&quot;min-w-0&quot;&gt;
                &lt;p class=&quot;text-sm font-semibold text-white truncate&quot;&gt;${t.title}&lt;/p&gt;
                &lt;p class=&quot;text-xs text-[#b3b3b3] truncate&quot;&gt;${t.artist}&lt;/p&gt;
              &lt;/div&gt;
            &lt;/div&gt;
            &lt;span class=&quot;text-xs text-[#b3b3b3] tabular-nums shrink-0&quot;&gt;${t.durationText}&lt;/span&gt;
          &lt;/div&gt;
        `
        )
        .join(&#39;&#39;);
    }

    function playCurrentDetailPlaylist(shuffled) {
      const pl = state.userPlaylists.find((p) =&gt; p.id === state.selectedDetailPlaylistId);
      if (!pl || !pl.trackIds.length) return;
      state.shuffle = shuffled;
      document.getElementById(&#39;shuffleBtn&#39;).classList.toggle(&#39;text-[#1ed760]&#39;, shuffled);
      const startId = shuffled
        ? pl.trackIds[Math.floor(Math.random() * pl.trackIds.length)]
        : pl.trackIds[0];
      playTrackById(startId);
    }

    function openPlaylistMenu(trackId, event) {
      if (event) event.stopPropagation();
      const track = TRACKS.find((t) =&gt; t.id === trackId);
      if (!track) return;
      state.pendingPlaylistTrackId = trackId;
      document.getElementById(&#39;playlistMenuTrackName&#39;).textContent = `${track.title} — ${track.artist}`;
      document.getElementById(&#39;playlistMenuOptions&#39;).innerHTML = state.userPlaylists
        .map(
          (pl) =&gt; `
          &lt;button type=&quot;button&quot; onclick=&quot;addTrackToPlaylist(&#39;${pl.id}&#39;)&quot; class=&quot;w-full flex items-center justify-between px-3 py-2 rounded-lg bg-[#181818] hover:bg-white/10 text-left text-xs text-white transition-colors&quot;&gt;
            &lt;span class=&quot;font-semibold truncate&quot;&gt;${pl.name}&lt;/span&gt;
            &lt;span class=&quot;text-[#b3b3b3] shrink-0 ml-2&quot;&gt;${pl.trackIds.length} songs&lt;/span&gt;
          &lt;/button&gt;
        `
        )
        .join(&#39;&#39;);
      const modal = document.getElementById(&#39;playlistMenuModal&#39;);
      modal.classList.remove(&#39;hidden&#39;);
      modal.classList.add(&#39;flex&#39;);
    }

    function closePlaylistMenu() {
      const modal = document.getElementById(&#39;playlistMenuModal&#39;);
      modal.classList.add(&#39;hidden&#39;);
      modal.classList.remove(&#39;flex&#39;);
      state.pendingPlaylistTrackId = null;
    }

    function addTrackToPlaylist(playlistId) {
      const pl = state.userPlaylists.find((p) =&gt; p.id === playlistId);
      if (!pl || !state.pendingPlaylistTrackId) return;
      if (!pl.trackIds.includes(state.pendingPlaylistTrackId)) {
        pl.trackIds.push(state.pendingPlaylistTrackId);
      }
      persistLibraryData();
      renderHomeShelves();
      renderLibrary();
      showToast(`Added to &quot;${pl.name}&quot;`);
      closePlaylistMenu();
    }

    function createPlaylistAndAdd() {
      const num = state.userPlaylists.length + 1;
      const trackId = state.pendingPlaylistTrackId || TRACKS[0].id;
      const track = TRACKS.find((t) =&gt; t.id === trackId) || TRACKS[0];
      state.userPlaylists.unshift({
        id: `pl-${Date.now()}`,
        name: `Priyanshu Mix #${num}`,
        trackIds: [trackId],
        coverUrl: getTrackCover(track),
        isSpotifyImport: false
      });
      persistLibraryData();
      renderHomeShelves();
      renderLibrary();
      showToast(`Created &quot;Priyanshu Mix #${num}&quot;`);
      closePlaylistMenu();
    }

    function playLikedCollection() {
      const firstLiked = TRACKS.find((t) =&gt; t.liked) || TRACKS[0];
      playTrackById(firstLiked.id);
    }

    // =========================================================================
    // 8. UI RENDERING &amp; NAVIGATION
    // =========================================================================
    function getTrackCover(track) {
      if (track &amp;&amp; track.youtubeId) {
        return `https://i.ytimg.com/vi/${track.youtubeId}/hqdefault.jpg`;
      }
      return &#39;https://i.ytimg.com/vi/W1S9AbHpWFY/hqdefault.jpg&#39;;
    }

    function formatSeconds(sec) {
      const s = Math.max(0, Math.floor(sec));
      const mins = Math.floor(s / 60);
      const rem = String(s % 60).padStart(2, &#39;0&#39;);
      return `${mins}:${rem}`;
    }

    function updateProgressUI() {
      const track = TRACKS[state.currentTrackIndex];
      const slider = document.getElementById(&#39;progressSlider&#39;);
      slider.max = track.duration || 210;
      slider.value = state.currentTime;
      const pct = Math.min(100, Math.max(0, (state.currentTime / (track.duration || 210)) * 100));
      slider.style.background = `linear-gradient(to right, #1ed760 ${pct}%, #4d4d4d ${pct}%)`;
      document.getElementById(&#39;currentTimeLabel&#39;).textContent = formatSeconds(state.currentTime);
      document.getElementById(&#39;durationLabel&#39;).textContent = formatSeconds(track.duration || 210);
    }

    function updateVolumeUI() {
      const slider = document.getElementById(&#39;volumeSlider&#39;);
      const effective = state.isMuted ? 0 : state.volume;
      slider.value = effective;
      slider.style.background = `linear-gradient(to right, #ffffff ${effective}%, #4d4d4d ${effective}%)`;
    }

    function updatePlayerUI() {
      const track = TRACKS[state.currentTrackIndex];
      document.getElementById(&#39;playerTitle&#39;).textContent = track.title;
      document.getElementById(&#39;playerArtist&#39;).textContent = track.artist;

      const coverImg = document.getElementById(&#39;playerCoverImg&#39;);
      coverImg.style.display = &#39;block&#39;;
      coverImg.src = getTrackCover(track);

      document.getElementById(&#39;sideTrackTitle&#39;).textContent = track.title;
      document.getElementById(&#39;sideTrackArtist&#39;).textContent = track.artist;
      document.getElementById(&#39;sideTrackAlbum&#39;).textContent = track.album;
      const sideLike = document.getElementById(&#39;sideLikeBtn&#39;);
      sideLike.textContent = track.liked ? &#39;♥&#39; : &#39;♡&#39;;
      sideLike.className = `${track.liked ? &#39;text-[#1ed760]&#39; : &#39;text-[#b3b3b3]&#39;} text-lg hover:scale-110 transition-transform shrink-0`;

      const likeBtn = document.getElementById(&#39;playerLikeBtn&#39;);
      likeBtn.classList.toggle(&#39;text-[#1ed760]&#39;, track.liked);
      likeBtn.classList.toggle(&#39;text-[#b3b3b3]&#39;, !track.liked);

      document.getElementById(&#39;playIcon&#39;).classList.toggle(&#39;hidden&#39;, state.isPlaying);
      document.getElementById(&#39;pauseIcon&#39;).classList.toggle(&#39;hidden&#39;, !state.isPlaying);

      const eq = document.getElementById(&#39;playerEq&#39;);
      eq.classList.toggle(&#39;hidden&#39;, !state.isPlaying);
      eq.classList.toggle(&#39;flex&#39;, state.isPlaying);

      updateProgressUI();
      renderHomeShelves();
      renderUpNextQueue();
    }

    function createTrackCard(track) {
      const currentTrack = TRACKS[state.currentTrackIndex];
      const isCurrentPlaying = state.isPlaying &amp;&amp; currentTrack &amp;&amp; currentTrack.id === track.id;

      return `
        &lt;article onclick=&quot;playTrackById(&#39;${track.id}&#39;)&quot; class=&quot;priyanshu-card ${isCurrentPlaying ? &#39;is-playing&#39; : &#39;&#39;} flex flex-col&quot;&gt;
          &lt;div class=&quot;relative mb-3 aspect-square w-full rounded-md overflow-hidden shadow-lg bg-[#282828]&quot;&gt;
            &lt;img src=&quot;${getTrackCover(track)}&quot; alt=&quot;${track.title}&quot; loading=&quot;lazy&quot; class=&quot;w-full h-full object-cover&quot; /&gt;
            &lt;button
              type=&quot;button&quot;
              aria-label=&quot;Play ${track.title}&quot;
              class=&quot;play-fab absolute bottom-2 right-2 w-11 h-11 rounded-full bg-[#1ed760] text-black flex items-center justify-center&quot;
            &gt;
              ${isCurrentPlaying
                ? &#39;&lt;svg class=&quot;w-5 h-5&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M2.7 1a.7.7 0 0 0-.7.7v12.6a.7.7 0 0 0 .7.7h2.6a.7.7 0 0 0 .7-.7V1.7a.7.7 0 0 0-.7-.7H2.7zm8 0a.7.7 0 0 0-.7.7v12.6a.7.7 0 0 0 .7.7h2.6a.7.7 0 0 0 .7-.7V1.7a.7.7 0 0 0-.7-.7h-2.6z&quot;/&gt;&lt;/svg&gt;&#39;
                : &#39;&lt;svg class=&quot;w-5 h-5 ml-0.5&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M3 1.713a.7.7 0 0 1 1.05-.607l10.89 6.288a.7.7 0 0 1 0 1.212L4.05 14.894A.7.7 0 0 1 3 14.288V1.713z&quot;/&gt;&lt;/svg&gt;&#39;
              }
            &lt;/button&gt;
          &lt;/div&gt;
          &lt;h3 class=&quot;text-sm font-bold text-white truncate&quot;&gt;${track.title}&lt;/h3&gt;
          &lt;p class=&quot;text-xs text-[#b3b3b3] truncate mt-1&quot;&gt;${track.artist}&lt;/p&gt;
        &lt;/article&gt;
      `;
    }

    function renderHomeShelves() {
      const quickIds = [&#39;t1&#39;, &#39;t2&#39;, &#39;t12&#39;, &#39;t14&#39;, &#39;t15&#39;, &#39;t18&#39;];
      document.getElementById(&#39;quickPickGrid&#39;).innerHTML = quickIds
        .map((id) =&gt; TRACKS.find((t) =&gt; t.id === id))
        .filter(Boolean)
        .map(
          (t) =&gt; `
          &lt;div onclick=&quot;playTrackById(&#39;${t.id}&#39;)&quot; class=&quot;group flex items-center gap-3 rounded-md bg-white/[0.07] hover:bg-white/[0.15] transition-colors overflow-hidden cursor-pointer pr-3&quot;&gt;
            &lt;img src=&quot;${getTrackCover(t)}&quot; alt=&quot;${t.title}&quot; class=&quot;w-12 h-12 sm:w-14 sm:h-14 shrink-0 object-cover bg-[#282828]&quot; /&gt;
            &lt;div class=&quot;min-w-0 flex-1&quot;&gt;
              &lt;p class=&quot;text-xs sm:text-sm font-bold text-white truncate&quot;&gt;${t.title}&lt;/p&gt;
              &lt;p class=&quot;text-[11px] text-[#b3b3b3] truncate&quot;&gt;${t.artist}&lt;/p&gt;
            &lt;/div&gt;
            &lt;span class=&quot;w-9 h-9 rounded-full bg-[#1ed760] text-black flex items-center justify-center opacity-0 group-hover:opacity-100 shadow-lg transition-opacity shrink-0&quot;&gt;
              &lt;svg class=&quot;w-4 h-4 ml-0.5&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M3 1.713a.7.7 0 0 1 1.05-.607l10.89 6.288a.7.7 0 0 1 0 1.212L4.05 14.894A.7.7 0 0 1 3 14.288V1.713z&quot;/&gt;&lt;/svg&gt;
            &lt;/span&gt;
          &lt;/div&gt;
        `
        )
        .join(&#39;&#39;);

      document.getElementById(&#39;bollywoodHitsRow&#39;).innerHTML = TRACKS.filter((t) =&gt; t.genre === &#39;Bollywood&#39;)
        .map(createTrackCard)
        .join(&#39;&#39;);

      document.getElementById(&#39;globalHitsRow&#39;).innerHTML = TRACKS.filter((t) =&gt; t.genre === &#39;Global Pop&#39;)
        .slice(0, 10)
        .map(createTrackCard)
        .join(&#39;&#39;);

      document.getElementById(&#39;popularArtistsRow&#39;).innerHTML = POPULAR_ARTISTS.map(
        (art) =&gt; `
        &lt;article onclick=&quot;quickSearchAndPlay(&#39;${art.query}&#39;)&quot; class=&quot;priyanshu-card flex flex-col items-center text-center&quot;&gt;
          &lt;div class=&quot;relative mb-3 aspect-square w-full rounded-full overflow-hidden shadow-lg bg-[#282828]&quot;&gt;
            &lt;img src=&quot;https://i.ytimg.com/vi/${art.coverId}/hqdefault.jpg&quot; alt=&quot;${art.name}&quot; loading=&quot;lazy&quot; class=&quot;w-full h-full object-cover&quot; /&gt;
            &lt;span class=&quot;play-fab absolute bottom-2 right-2 w-10 h-10 rounded-full bg-[#1ed760] text-black flex items-center justify-center&quot;&gt;
              &lt;svg class=&quot;w-4 h-4 ml-0.5&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M3 1.713a.7.7 0 0 1 1.05-.607l10.89 6.288a.7.7 0 0 1 0 1.212L4.05 14.894A.7.7 0 0 1 3 14.288V1.713z&quot;/&gt;&lt;/svg&gt;
            &lt;/span&gt;
          &lt;/div&gt;
          &lt;h3 class=&quot;text-sm font-bold text-white truncate w-full&quot;&gt;${art.name}&lt;/h3&gt;
          &lt;p class=&quot;text-xs text-[#b3b3b3] truncate w-full mt-0.5&quot;&gt;${art.role}&lt;/p&gt;
        &lt;/article&gt;
      `
      ).join(&#39;&#39;);

      document.getElementById(&#39;homeImportedPlaylistsRow&#39;).innerHTML = state.userPlaylists
        .map(
          (pl) =&gt; `
          &lt;article onclick=&quot;openPlaylistDetail(&#39;${pl.id}&#39;)&quot; class=&quot;priyanshu-card flex flex-col&quot;&gt;
            &lt;div class=&quot;relative mb-3 aspect-square w-full rounded-md overflow-hidden shadow-lg bg-[#282828]&quot;&gt;
              &lt;img src=&quot;${pl.coverUrl || getTrackCover(TRACKS[0])}&quot; alt=&quot;${pl.name}&quot; class=&quot;w-full h-full object-cover&quot; /&gt;
              &lt;span class=&quot;play-fab absolute bottom-2 right-2 w-11 h-11 rounded-full bg-[#1ed760] text-black flex items-center justify-center&quot;&gt;
                &lt;svg class=&quot;w-5 h-5 ml-0.5&quot; viewBox=&quot;0 0 16 16&quot; fill=&quot;currentColor&quot;&gt;&lt;path d=&quot;M3 1.713a.7.7 0 0 1 1.05-.607l10.89 6.288a.7.7 0 0 1 0 1.212L4.05 14.894A.7.7 0 0 1 3 14.288V1.713z&quot;/&gt;&lt;/svg&gt;
              &lt;/span&gt;
            &lt;/div&gt;
            &lt;h3 class=&quot;text-sm font-bold text-white truncate&quot;&gt;${pl.name}&lt;/h3&gt;
            &lt;p class=&quot;text-xs text-[#b3b3b3] truncate mt-1&quot;&gt;${pl.trackIds.length} songs · ${pl.isSpotifyImport ? &#39;Spotify Import&#39; : &#39;Playlist&#39;}&lt;/p&gt;
          &lt;/article&gt;
        `
        )
        .join(&#39;&#39;);

      document.getElementById(&#39;chillLofiRow&#39;).innerHTML = TRACKS.filter((t) =&gt; t.genre === &#39;Lo-Fi &amp; Synth&#39;)
        .map(createTrackCard)
        .join(&#39;&#39;);

      renderFullCatalogTable();
    }

    function setCatalogGenre(genre) {
      state.selectedGenre = genre;
      renderFullCatalogTable();
    }

    function renderFullCatalogTable() {
      const genres = [&#39;All&#39;, &#39;Bollywood&#39;, &#39;Global Pop&#39;, &#39;Lo-Fi &amp; Synth&#39;];
      const pillsEl = document.getElementById(&#39;genreFilterPills&#39;);
      if (pillsEl) {
        pillsEl.innerHTML = genres
          .map((g) =&gt; {
            const active = state.selectedGenre === g;
            return `&lt;button type=&quot;button&quot; onclick=&quot;setCatalogGenre(&#39;${g}&#39;)&quot; class=&quot;px-3 py-1 rounded-full text-xs font-semibold shrink-0 transition-colors ${
              active ? &#39;bg-[#1ed760] text-black&#39; : &#39;bg-[#282828] hover:bg-[#333333] text-white&#39;
            }&quot;&gt;${g}&lt;/button&gt;`;
          })
          .join(&#39;&#39;);
      }

      const filtered = state.selectedGenre === &#39;All&#39; ? TRACKS : TRACKS.filter((t) =&gt; t.genre === state.selectedGenre);
      document.getElementById(&#39;catalogTotalCount&#39;).textContent = filtered.length;

      const currentTrack = TRACKS[state.currentTrackIndex];
      document.getElementById(&#39;fullCatalogTable&#39;).innerHTML = filtered
        .map((t, idx) =&gt; {
          const isCurrent = currentTrack &amp;&amp; currentTrack.id === t.id;
          return `
            &lt;div onclick=&quot;playTrackById(&#39;${t.id}&#39;)&quot; class=&quot;flex items-center justify-between gap-3 px-4 py-2.5 hover:bg-white/10 cursor-pointer transition-colors ${isCurrent ? &#39;bg-white/[0.06]&#39; : &#39;&#39;}&quot;&gt;
              &lt;div class=&quot;flex items-center gap-3 min-w-0 flex-1&quot;&gt;
                &lt;span class=&quot;w-5 text-xs ${isCurrent ? &#39;text-[#1ed760] font-bold&#39; : &#39;text-[#b3b3b3]&#39;} text-right shrink-0&quot;&gt;${idx + 1}&lt;/span&gt;
                &lt;img src=&quot;${getTrackCover(t)}&quot; alt=&quot;${t.title}&quot; loading=&quot;lazy&quot; class=&quot;w-10 h-10 rounded shrink-0 object-cover bg-[#282828]&quot; /&gt;
                &lt;div class=&quot;min-w-0 flex-1&quot;&gt;
                  &lt;p class=&quot;text-sm font-semibold ${isCurrent ? &#39;text-[#1ed760]&#39; : &#39;text-white&#39;} truncate&quot;&gt;${t.title}&lt;/p&gt;
                  &lt;p class=&quot;text-xs text-[#b3b3b3] truncate&quot;&gt;${t.artist} · &lt;span class=&quot;text-white/60&quot;&gt;${t.album}&lt;/span&gt;&lt;/p&gt;
                &lt;/div&gt;
              &lt;/div&gt;
              &lt;div class=&quot;flex items-center gap-3 sm:gap-4 shrink-0&quot;&gt;
                &lt;span class=&quot;hidden sm:inline-block px-2 py-0.5 rounded-full bg-white/5 text-[10px] font-medium text-[#b3b3b3]&quot;&gt;${t.genre}&lt;/span&gt;
                &lt;button type=&quot;button&quot; onclick=&quot;toggleTrackLikeById(&#39;${t.id}&#39;, event)&quot; title=&quot;Like song&quot; class=&quot;${t.liked ? &#39;text-[#1ed760]&#39; : &#39;text-[#b3b3b3] hover:text-white&#39;} text-sm hover:scale-110 transition-transform&quot;&gt;
                  ${t.liked ? &#39;♥&#39; : &#39;♡&#39;}
                &lt;/button&gt;
                &lt;button type=&quot;button&quot; onclick=&quot;openPlaylistMenu(&#39;${t.id}&#39;, event)&quot; title=&quot;Add to playlist&quot; class=&quot;text-[#b3b3b3] hover:text-white text-sm font-bold px-1.5 py-0.5 rounded hover:bg-white/10 transition-colors&quot;&gt;
                  +
                &lt;/button&gt;
                &lt;span class=&quot;text-xs text-[#b3b3b3] tabular-nums w-9 text-right&quot;&gt;${t.durationText}&lt;/span&gt;
              &lt;/div&gt;
            &lt;/div&gt;
          `;
        })
        .join(&#39;&#39;);
    }

    function renderUpNextQueue() {
      const container = document.getElementById(&#39;upNextQueueList&#39;);
      if (!container) return;
      const upcoming = [];
      for (let i = 1; i &lt;= 6; i++) {
        upcoming.push(TRACKS[(state.currentTrackIndex + i) % TRACKS.length]);
      }
      container.innerHTML = upcoming
        .map(
          (t) =&gt; `
          &lt;button type=&quot;button&quot; onclick=&quot;playTrackById(&#39;${t.id}&#39;)&quot; class=&quot;w-full flex items-center gap-2.5 p-1.5 rounded-lg hover:bg-white/10 text-left transition-colors&quot;&gt;
            &lt;img src=&quot;${getTrackCover(t)}&quot; alt=&quot;${t.title}&quot; class=&quot;w-9 h-9 rounded object-cover shrink-0 bg-[#282828]&quot; /&gt;
            &lt;div class=&quot;min-w-0 flex-1&quot;&gt;
              &lt;p class=&quot;text-xs font-semibold text-white truncate&quot;&gt;${t.title}&lt;/p&gt;
              &lt;p class=&quot;text-[11px] text-[#b3b3b3] truncate&quot;&gt;${t.artist}&lt;/p&gt;
            &lt;/div&gt;
            &lt;span class=&quot;text-[10px] text-[#b3b3b3] shrink-0&quot;&gt;${t.durationText}&lt;/span&gt;
          &lt;/button&gt;
        `
        )
        .join(&#39;&#39;);
    }

    function renderLibrary() {
      const likedTracks = TRACKS.filter((t) =&gt; t.liked);
      document.getElementById(&#39;sidebarLikedCount&#39;).textContent = likedTracks.length;
      document.getElementById(&#39;likedHeroCount&#39;).textContent = likedTracks.length;

      const sidebarItems = [
        { name: &#39;Liked Songs&#39;, meta: `Playlist · ${likedTracks.length} songs`, action: () =&gt; navigateTo(&#39;library&#39;), coverUrl: getTrackCover(likedTracks[0] || TRACKS[0]) },
        ...state.userPlaylists.map((p) =&gt; ({
          name: p.name,
          meta: `${p.isSpotifyImport ? &#39;Spotify Import&#39; : &#39;Playlist&#39;} · ${p.trackIds.length} songs`,
          action: () =&gt; openPlaylistDetail(p.id),
          coverUrl: p.coverUrl || getTrackCover(TRACKS[0])
        }))
      ];

      document.getElementById(&#39;sidebarLibraryList&#39;).innerHTML = sidebarItems
        .map(
          (item, i) =&gt; `
          &lt;button type=&quot;button&quot; data-lib-idx=&quot;${i}&quot; onclick=&quot;${i === 0 ? &quot;navigateTo(&#39;library&#39;)&quot; : `openPlaylistDetail(&#39;${state.userPlaylists[i - 1].id}&#39;)`}&quot; class=&quot;w-full flex items-center gap-3 p-2 rounded-lg hover:bg-[#1a1a1a] text-left transition-colors&quot;&gt;
            &lt;img src=&quot;${item.coverUrl}&quot; alt=&quot;${item.name}&quot; class=&quot;w-11 h-11 rounded-md shrink-0 object-cover bg-[#282828]&quot; /&gt;
            &lt;div class=&quot;min-w-0 flex-1&quot;&gt;
              &lt;p class=&quot;text-sm font-medium text-white truncate&quot;&gt;${item.name}&lt;/p&gt;
              &lt;p class=&quot;text-xs text-[#b3b3b3] truncate&quot;&gt;${item.meta}&lt;/p&gt;
            &lt;/div&gt;
          &lt;/button&gt;
        `
        )
        .join(&#39;&#39;);

      document.getElementById(&#39;libraryPlaylistsGrid&#39;).innerHTML = state.userPlaylists
        .map(
          (pl) =&gt; `
          &lt;div onclick=&quot;openPlaylistDetail(&#39;${pl.id}&#39;)&quot; class=&quot;priyanshu-card flex items-center gap-3.5&quot;&gt;
            &lt;img src=&quot;${pl.coverUrl || getTrackCover(TRACKS[0])}&quot; alt=&quot;${pl.name}&quot; class=&quot;w-16 h-16 rounded-md object-cover shrink-0 bg-[#282828]&quot; /&gt;
            &lt;div class=&quot;min-w-0 flex-1&quot;&gt;
              &lt;span class=&quot;text-[10px] font-bold uppercase text-[#1ed760]&quot;&gt;${pl.isSpotifyImport ? &#39;Spotify Import&#39; : &#39;Playlist&#39;}&lt;/span&gt;
              &lt;h4 class=&quot;text-sm font-bold text-white truncate&quot;&gt;${pl.name}&lt;/h4&gt;
              &lt;p class=&quot;text-xs text-[#b3b3b3] mt-0.5&quot;&gt;${pl.trackIds.length} songs · Click to open&lt;/p&gt;
            &lt;/div&gt;
          &lt;/div&gt;
        `
        )
        .join(&#39;&#39;);

      document.getElementById(&#39;likedTracksTable&#39;).innerHTML = likedTracks.length
        ? likedTracks
            .map(
              (t, i) =&gt; `
              &lt;div onclick=&quot;playTrackById(&#39;${t.id}&#39;)&quot; class=&quot;flex items-center justify-between gap-3 px-4 py-2.5 hover:bg-white/5 cursor-pointer transition-colors&quot;&gt;
                &lt;div class=&quot;flex items-center gap-3 min-w-0&quot;&gt;
                  &lt;span class=&quot;w-5 text-xs text-[#b3b3b3] text-right&quot;&gt;${i + 1}&lt;/span&gt;
                  &lt;img src=&quot;${getTrackCover(t)}&quot; alt=&quot;${t.title}&quot; class=&quot;w-10 h-10 rounded shrink-0 object-cover bg-[#282828]&quot; /&gt;
                  &lt;div class=&quot;min-w-0&quot;&gt;
                    &lt;p class=&quot;text-sm font-semibold text-white truncate&quot;&gt;${t.title}&lt;/p&gt;
                    &lt;p class=&quot;text-xs text-[#b3b3b3] truncate&quot;&gt;${t.artist}&lt;/p&gt;
                  &lt;/div&gt;
                &lt;/div&gt;
                &lt;div class=&quot;flex items-center gap-4 shrink-0&quot;&gt;
                  &lt;button type=&quot;button&quot; onclick=&quot;toggleTrackLikeById(&#39;${t.id}&#39;, event)&quot; class=&quot;text-[#1ed760] hover:scale-110 transition-transform&quot; title=&quot;Remove from Liked&quot;&gt;
                    ♥
                  &lt;/button&gt;
                  &lt;span class=&quot;text-xs text-[#b3b3b3] tabular-nums&quot;&gt;${t.durationText}&lt;/span&gt;
                &lt;/div&gt;
              &lt;/div&gt;
            `
            )
            .join(&#39;&#39;)
        : `&lt;div class=&quot;p-6 text-center text-xs text-[#b3b3b3]&quot;&gt;No liked songs yet. Click the heart icon on any track to save it here.&lt;/div&gt;`;
    }

    function navigateTo(viewName, scrollTop = true) {
      document.querySelectorAll(&#39;.view-section&#39;).forEach((sec) =&gt; sec.classList.add(&#39;hidden&#39;));
      const target = document.getElementById(`view-${viewName}`);
      if (target) target.classList.remove(&#39;hidden&#39;);

      document.querySelectorAll(&#39;.nav-btn&#39;).forEach((btn) =&gt; {
        const active = btn.dataset.nav === viewName;
        if (btn.closest(&#39;aside&#39;)) {
          btn.classList.toggle(&#39;bg-white/10&#39;, active);
          btn.classList.toggle(&#39;text-white&#39;, active);
          btn.classList.toggle(&#39;text-[#b3b3b3]&#39;, !active);
        } else {
          btn.classList.toggle(&#39;text-white&#39;, active);
          btn.classList.toggle(&#39;text-[#b3b3b3]&#39;, !active);
        }
      });

      if (scrollTop) {
        document.getElementById(&#39;mainScrollContainer&#39;).scrollTo({ top: 0, behavior: &#39;smooth&#39; });
      }
    }

    function filterHomeCategory(category, btnEl) {
      document.querySelectorAll(&#39;.home-chip&#39;).forEach((chip) =&gt; {
        chip.classList.remove(&#39;bg-white&#39;, &#39;text-black&#39;);
        chip.classList.add(&#39;bg-[#282828]&#39;, &#39;text-white&#39;);
      });
      btnEl.classList.remove(&#39;bg-[#282828]&#39;, &#39;text-white&#39;);
      btnEl.classList.add(&#39;bg-white&#39;, &#39;text-black&#39;);

      document.querySelectorAll(&#39;[data-home-section]&#39;).forEach((sec) =&gt; {
        if (category === &#39;all&#39; || sec.dataset.homeSection === category) {
          sec.classList.remove(&#39;hidden&#39;);
        } else {
          sec.classList.add(&#39;hidden&#39;);
        }
      });
    }

    function toggleRightPanel() {
      const panel = document.getElementById(&#39;rightVideoPanel&#39;);
      const isHidden = panel.classList.contains(&#39;hidden&#39;);
      if (isHidden) {
        panel.classList.remove(&#39;hidden&#39;);
        panel.classList.add(&#39;flex&#39;);
      } else {
        panel.classList.add(&#39;hidden&#39;);
        panel.classList.remove(&#39;flex&#39;);
      }
    }

    function toggleVideoCollapse() {
      state.videoMinimized = !state.videoMinimized;
      const wrapper = document.getElementById(&#39;ytPlayerWrapper&#39;);
      const btn = document.getElementById(&#39;collapseVideoBtn&#39;);
      if (state.videoMinimized) {
        wrapper.style.height = &#39;1px&#39;;
        wrapper.style.opacity = &#39;0.01&#39;;
        btn.textContent = &#39;Expand Video&#39;;
      } else {
        wrapper.style.height = &#39;&#39;;
        wrapper.style.opacity = &#39;1&#39;;
        btn.textContent = &#39;Minimize&#39;;
      }
    }

    let toastTimer = null;
    function showToast(msg) {
      const el = document.getElementById(&#39;priyanshuToast&#39;);
      document.getElementById(&#39;priyanshuToastText&#39;).textContent = msg;
      el.classList.remove(&#39;opacity-0&#39;, &#39;translate-y-2&#39;);
      el.classList.add(&#39;opacity-100&#39;, &#39;translate-y-0&#39;);
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() =&gt; {
        el.classList.remove(&#39;opacity-100&#39;, &#39;translate-y-0&#39;);
        el.classList.add(&#39;opacity-0&#39;, &#39;translate-y-2&#39;);
      }, 2600);
    }

    function setGreeting() {
      const hr = new Date().getHours();
      const label = hr &lt; 12 ? &#39;Good morning&#39; : hr &lt; 18 ? &#39;Good afternoon&#39; : &#39;Good evening&#39;;
      document.getElementById(&#39;greetingHeading&#39;).textContent = `${label}, Priyanshu`;
    }

    // Initialize Application
    if (isLocalFileProtocol) {
      document.getElementById(&#39;fileProtocolBanner&#39;).classList.remove(&#39;hidden&#39;);
      document.getElementById(&#39;audioEngineBtn&#39;).textContent = &#39;Player: Offline Studio Synth&#39;;
      document.getElementById(&#39;playbackSourceBadge&#39;).textContent = &#39;Studio Synth&#39;;
    }
    if (state.ytApiKey) {
      document.getElementById(&#39;ytApiKeyInput&#39;).value = state.ytApiKey;
    }
    setGreeting();
    renderHomeShelves();
    renderLibrary();
    updatePlayerUI();
    updateVolumeUI();
  &lt;/script&gt;
&lt;/body&gt;
&lt;/html&gt;" data-tile-id="content_0" data-enable-html-sites-gen-ai="false" data-is-liquid-artifact="false" data-enable-liquid-apps-vertical-scrolling="false" data-is-interactive-full-page-embed="true" data-in-editor="false" jsaction="rcuQ6b:WYd;"><div class="EmVfjc qs41qe UzswCe" data-loadingmessage=" " jscontroller="qAKInc" jsaction="animationend:kWijWc;dyRcpb:dyRcpb" data-active="true" jsname="Hy6Uif"><div class="Cg7hO" aria-live="assertive" jsname="vyyg5"> </div><div jsname="Hxlbvc" class="xu46lf"><div class="ir3uv uWlRce co39ub"><div class="xq3j6 ERcjC"><div class="X6jHbb GOJTSe"></div></div><div class="HBnAAc"><div class="X6jHbb GOJTSe"></div></div><div class="xq3j6 dj3yTd"><div class="X6jHbb GOJTSe"></div></div></div><div class="ir3uv GFoASc Cn087"><div class="xq3j6 ERcjC"><div class="X6jHbb GOJTSe"></div></div><div class="HBnAAc"><div class="X6jHbb GOJTSe"></div></div><div class="xq3j6 dj3yTd"><div class="X6jHbb GOJTSe"></div></div></div><div class="ir3uv WpeOqd hfsr6b"><div class="xq3j6 ERcjC"><div class="X6jHbb GOJTSe"></div></div><div class="HBnAAc"><div class="X6jHbb GOJTSe"></div></div><div class="xq3j6 dj3yTd"><div class="X6jHbb GOJTSe"></div></div></div><div class="ir3uv rHV3jf EjXFBf"><div class="xq3j6 ERcjC"><div class="X6jHbb GOJTSe"></div></div><div class="HBnAAc"><div class="X6jHbb GOJTSe"></div></div><div class="xq3j6 dj3yTd"><div class="X6jHbb GOJTSe"></div></div></div></div></div><iframe jsname="WMhH6e" class=" YMEQtf" frameborder="0" sandbox="allow-scripts allow-popups allow-forms allow-same-origin allow-popups-to-escape-sandbox allow-downloads allow-storage-access-by-user-activation" id="content_0" name="content_0" scrolling="auto" title="Custom embed" aria-label="Custom embed"></iframe></div></div></div></div></div></div><div jscontroller="j1RDQb" jsaction="rcuQ6b:rcuQ6b;MxH79b:JdcaS;FaOgy:XuHpsb;" class="dZA9kd ynRLnc" data-last-updated-at-time="1796110297564" data-is-preview="false"><div role="button" class="U26fgb JRtysb WzwrXb I12f0b K2mXPb zXBiaf ynRLnc" jscontroller="iSvg6e" jsaction="click:cOuCgd; mousedown:UX7yZ; mouseup:lbsD7e; mouseenter:tfO1Yc; mouseleave:JywGue; focus:AHmuwe; blur:O22p3e; contextmenu:mg9Pef;touchstart:p6p2H; touchmove:FwuNnf; touchend:yfqBxc(preventDefault=true); touchcancel:JMtRjd;;keydown:I481le;" jsshadow jsname="Bg3gkf" aria-label="Site actions" aria-disabled="false" tabindex="0" aria-haspopup="true" aria-expanded="false" data-menu-corner="bottom-start" data-anchor-corner="top-start"><div class="NWlf3e MbhUzd" jsname="ksKsZd"></div><span jsslot class="MhXXcc oJeWuf"><span class="Lw7GHd snByac"><svg width="24" height="24" viewBox="0 0 24 24" focusable="false" class=" NMm5M"><path d="M11 17h2v-6h-2v6zm1-15C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zM11 9h2V7h-2v2z"/></svg></span></span><div jsname="xl07Ob" style="display:none" aria-hidden="true"><div class="JPdR6b hVNH5c" jscontroller="uY3Nvd" jsaction="IpSVtb:TvD9Pc;fEN2Ze:xzS4ub;frq95c:LNeFm;cFpp9e:J9oOtd; click:H8nU8b; mouseup:H8nU8b; keydown:I481le; keypress:Kr2w4b; blur:O22p3e; focus:H8nU8b" role="menu" tabindex="0" style="position:fixed"><div class="XvhY1d" jsaction="mousedown:p8EH2c; touchstart:p8EH2c;"><div class="JAPqpe K0NPx"><span jsslot class="z80M1 FeRvI" jsaction="click:o6ZaF(preventDefault=true); mousedown:lAhnzb; mouseup:Osgxgf; mouseenter:SKyDAe; mouseleave:xq3APb;touchstart:jJiBRc; touchmove:kZeBdd; touchend:VfAz8" jsname="j7LFlb" aria-label="Google Sites" role="menuitem" tabindex="-1"><div class="aBBjbd MbhUzd" jsname="ksKsZd"></div><div class="uyYuVb oJeWuf" jsaction="JIbuQc:Toy3n;" jsname="V2zOu"><div class="jO7h3c">Google Sites</div></div></span><span jsslot class="z80M1 FeRvI" jsaction="click:o6ZaF(preventDefault=true); mousedown:lAhnzb; mouseup:Osgxgf; mouseenter:SKyDAe; mouseleave:xq3APb;touchstart:jJiBRc; touchmove:kZeBdd; touchend:VfAz8" jsname="j7LFlb" aria-label="Report abuse" role="menuitem" tabindex="-1"><div class="aBBjbd MbhUzd" jsname="ksKsZd"></div><div class="uyYuVb oJeWuf" jscontroller="HYv29e" jsaction="JIbuQc:dQ6O0c;" jsname="lV5oke" data-abuse-reporting-widget-proto="%.@.null,&quot;https://sites.google.com/view/priyanshu-music-web-player/full-page-embed&quot;]"><div class="jO7h3c">Report abuse</div></div></span><span jsslot class="z80M1 FeRvI" jsaction="click:o6ZaF(preventDefault=true); mousedown:lAhnzb; mouseup:Osgxgf; mouseenter:SKyDAe; mouseleave:xq3APb;touchstart:jJiBRc; touchmove:kZeBdd; touchend:VfAz8" jsname="j7LFlb" aria-label="Page details" role="menuitem" tabindex="-1"><div class="aBBjbd MbhUzd" jsname="ksKsZd"></div><div class="uyYuVb oJeWuf" jsaction="JIbuQc:hriXLd;" jsname="Rg8K2c"><div class="jO7h3c">Page details</div></div></span></div></div></div></div></div></div><div jscontroller="j1RDQb" jsaction="focusin:gBxDVb(srlkmf); focusout:zvXhGb(srlkmf); click:ro2KTd(psdQ5e);JIbuQc:DSypkd(Bg3gkf);MxH79b:JdcaS;rcuQ6b:rcuQ6b;" class="LqzjUe ynRLnc" data-last-updated-at-time="1796110297564" data-is-preview="false"><div jsname="psdQ5e" class="Q0cSn"></div><div jsname="bN97Pc" class="hBW7Hb"><div role="button" class="U26fgb mUbCce fKz7Od kpPxtd QMuaBc M9Bg4d" jscontroller="VXdfxd" jsaction="click:cOuCgd; mousedown:UX7yZ; mouseup:lbsD7e; mouseenter:tfO1Yc; mouseleave:JywGue; focus:AHmuwe; blur:O22p3e; contextmenu:mg9Pef;touchstart:p6p2H; touchmove:FwuNnf; touchend:yfqBxc(preventDefault=true); touchcancel:JMtRjd;" jsshadow jsname="Bg3gkf" aria-label="Site actions" aria-disabled="false" tabindex="-1" aria-hidden="true"><div class="VTBa7b MbhUzd" jsname="ksKsZd"></div><span jsslot class="xjKiLb"><span class="Ce1Y1c" style="top: -12px"><svg width="24" height="24" viewBox="0 0 24 24" focusable="false" class=" NMm5M"><path d="M11 17h2v-6h-2v6zm1-15C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm0 18c-4.41 0-8-3.59-8-8s3.59-8 8-8 8 3.59 8 8-3.59 8-8 8zM11 9h2V7h-2v2z"/></svg></span></span></div><div jsname="srlkmf" class="hUphyc"><div class="YkaBSd"><div class="iBkmkf"><span>Page updated</span> <span jsname="CFIm1b" class="dji00c" jsaction="AHmuwe:eGiyHb; mouseover:eGiyHb;" tabindex="0" role="contentinfo"></span></div></div><div class="YkaBSd" jsaction="click:Toy3n;"><div role="button" class="U26fgb kpPxtd J7BuEb" jsshadow jsname="V2zOu" aria-disabled="false" tabindex="0">Google Sites</div></div><div class="YkaBSd" jscontroller="HYv29e" jsaction="click:dQ6O0c;" data-abuse-reporting-widget-proto="%.@.null,&quot;https://sites.google.com/view/priyanshu-music-web-player/full-page-embed&quot;]"><div role="button" class="U26fgb kpPxtd J7BuEb" jsshadow aria-label="Report abuse" aria-disabled="false" tabindex="0">Report abuse</div></div></div></div></div></div></div></div><script nonce="t5QT6j54aipWTe2EOTmKFA">DOCS_timing['cov']=new Date().getTime();</script><script src="https://www.gstatic.com/_/atari/_/js/k=atari.vw.en_US.qUNOjjvBM6s.O/am=AAAAAAOA/d=1/rs=AGEqA5njuFkulvnzd-bV8MyweAbeE0pJgA/m=view" id="base-js" nonce="t5QT6j54aipWTe2EOTmKFA"></script></div></div><div jscontroller="YV8yqd" jsaction="rcuQ6b:npT2md"></div></body></html>
