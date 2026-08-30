<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>HafiyZencrypt • 12-VM PROTECTOR</title>
<style>
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html,body{min-height:100%}
body{background:#020208;color:#00ffcc;font-family:"Courier New",monospace;padding:8px}
.container{width:100%;max-width:560px;margin:auto;padding:14px;border:2px solid #00ffcc;border-radius:20px;background:radial-gradient(circle at 50% 0%,#082c25 0%,#03050b 55%,#020208 100%);box-shadow:0 0 30px #00ffcc12}
.title{text-align:center;font-size:20px;font-weight:900;letter-spacing:2px;margin-bottom:5px}
.subtitle{text-align:center;font-size:9px;opacity:.65;margin-bottom:14px}
button{border:0;cursor:pointer;font-family:inherit;font-weight:900}
.main{width:100%;padding:14px;border-radius:14px;background:linear-gradient(90deg,#00ffcc,#00aaff,#8b5cf6,#ff22aa);color:#000;font-size:13px;margin-bottom:12px}
.main:active,.small-btn:active{transform:scale(.97)}
.status{display:none;padding:10px;margin-bottom:12px;border-radius:10px;border:1px solid #00ffcc;background:#00ffcc10;text-align:center;font-size:10px;font-weight:bold;word-break:break-word}
.status.error{color:#ff5577;border-color:#ff5577;background:#ff557710}
.label{font-size:10px;font-weight:bold;margin:9px 0 5px}
textarea,input{width:100%;border:1px solid #00ffcc44;border-radius:11px;background:#000000bb;color:#00ffcc;outline:none;font-family:inherit}
textarea{min-height:190px;resize:vertical;padding:12px;font-size:11px}
#output{min-height:220px;font-size:6px}
input{padding:11px;font-size:10px;margin-bottom:7px}
.panel{display:none;margin-top:12px;padding:12px;border-radius:13px;border:1px solid #00ffcc33}
.buttons{display:flex;gap:8px;margin-top:8px}
.small-btn{flex:1;padding:12px 7px;border-radius:11px;background:linear-gradient(135deg,#00ffcc,#00aaff);color:#000;font-size:10px}
.pink{background:linear-gradient(135deg,#ff22aa,#8b5cf6);color:#fff}
.info{margin-top:12px;padding:10px;border-radius:10px;border:1px solid #ffffff18;color:#999;font-size:8px;line-height:1.55}
.ok{color:#00ffcc}.warn{color:#ffaa44}
@media(max-width:360px){.container{padding:10px}.title{font-size:17px}textarea{min-height:170px}.small-btn{font-size:9px}}
</style>
</head>
<body>
<div class="container">
<div class="title">HAFIY ZENCRYPT</div>
<div class="subtitle">LUAU • 12 NESTED VM • HAFIYZENCRYPT BANNER • 100–500KB</div>
<button class="main" onclick="BUILD()">🔐 BUILD PROTECTED LUAU</button>
<div id="status" class="status"></div>
<div class="label">SOURCE LUA / LUAU</div>
<textarea id="source" spellcheck="false" placeholder="Paste your Lua or Luau script..."></textarea>
<div id="panel" class="panel">
<div class="label">PROTECTED OUTPUT</div>
<textarea id="output" readonly spellcheck="false"></textarea>
<div class="buttons">
<button class="small-btn" onclick="COPY_OUTPUT()">📋 COPY</button>
<button class="small-btn pink" onclick="SAVE_OUTPUT()">💾 SAVE</button>
</div>
<div class="label">SIZE</div><input id="size" readonly>
<div class="label">PROTECTION</div><input id="layers" readonly>
<div class="label">🔗 PASTEFY RAW LINK</div><input id="rawlink" readonly placeholder="UPLOADING...">
<div class="label">⚡ LOADSTRING</div><input id="loadstring" readonly placeholder="...">
<div class="buttons">
<button class="small-btn" onclick="COPY_LINK()">📋 COPY LINK</button>
<button class="small-btn pink" onclick="COPY_LS()">📋 COPY LOADSTRING</button>
<button class="small-btn pink" onclick="RETRY()">🔄 RETRY</button>
</div>
<div class="info">
<span class="ok">✓</span> HAFIY ZENCRYPT ASCII banner.<br>
<span class="ok">✓</span> 12 nested VM layers (auto-caps at 500KB).<br>
<span class="ok">✓</span> Fast decoder (table.concat + byte-lookup).<br>
<span class="ok">✓</span> Anti-dump taunt: "baby deobfuscator got caught" + bit32 fallback.<br>
<span class="ok">✓</span> UTF-8 safe + chain verification + Pastefy.
</div>
</div>
</div>
<script>
"use strict";
const PASTEFY_KEY='xwDKNYuwgUCYiEHk8u2UfbInKZ01VcYRC9zk2iXtZEUkZL9QQQ045wb3uzLV';
const TAUNT="baby deobfuscator got caught";
const LAYER_TARGET=12;
const MIN_SIZE=100*1024;
const MAX_SIZE=500*1024;
const INNER_BUDGET=Math.floor((MAX_SIZE-4096)/1.34);
let LAST_OUTPUT="";
let LAST_COUNT=0;

const FONT={
"H":["██╗  ██╗","██║  ██║","███████║","██╔══██║","██║  ██║","╚═╝  ╚═╝"],
"A":[" █████╗ ","██╔══██╗","███████║","██╔══██║","██║  ██║","╚═╝  ╚═╝"],
"F":["███████╗","██╔════╝","█████╗  ","██╔══╝  ","██║     ","╚═╝     "],
"I":["██╗","██║","██║","██║","██║","╚═╝"],
"Y":["██╗   ██╗","╚██╗ ██╔╝"," ╚████╔╝ ","  ╚██╔╝  ","   ██╔╝  ","   ╚═╝   "],
"Z":["███████╗","╚══███╔╝","  ███╔╝ "," ███╔╝  ","███████╗","╚══════╝"],
"E":["███████╗","██╔════╝","█████╗  ","██╔══╝  ","███████╗","╚══════╝"],
"N":["███╗   ██╗","████╗  ██║","██╔██╗ ██║","██║╚██╗██║","██║ ╚████║","╚═╝  ╚═╝"],
"C":[" ██████╗","██╔════╝","██║     ","██║     ","╚██████╗"," ╚═════╝"],
"R":["██████╗ ","██╔══██╗","██████╔╝","██╔══██╗","██║  ██║","╚═╝  ╚═╝"],
"P":["██████╗ ","██╔══██╗","██████╔╝","██╔═══╝ ","██║     ","╚═╝     "],
"T":["████████╗","╚══██╔══╝","   ██║   ","   ██║   ","   ██║   ","   ╚═╝   "],
" ":["  ","  ","  ","  ","  ","  "]
};
function RENDER(w){const L=["","","","","",""];for(const c of w){const g=FONT[c]||FONT[" "];for(let i=0;i<6;i++)L[i]+=g[i]+" ";}return L.join("\n");}

function RAND(min,max){return Math.floor(Math.random()*(max-min+1))+min}
function UTF8_ENCODE(t){return Array.from(new TextEncoder().encode(t))}
function UTF8_DECODE(b){return new TextDecoder().decode(new Uint8Array(b))}
function XOR_BYTES(bytes,key,step){const out=new Array(bytes.length);for(let i=0;i<bytes.length;i++){out[i]=(bytes[i]^((key+(i*step))&255))&255;}return out;}

const B64_CHARS="ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/";
function B64_ENCODE(bytes){let out="";for(let i=0;i<bytes.length;i+=3){const a=bytes[i];const hasB=i+1<bytes.length;const hasC=i+2<bytes.length;const b=hasB?bytes[i+1]:0;const c=hasC?bytes[i+2]:0;const n=(a<<16)|(b<<8)|c;out+=B64_CHARS[(n>>>18)&63];out+=B64_CHARS[(n>>>12)&63];out+=hasB?B64_CHARS[(n>>>6)&63]:"=";out+=hasC?B64_CHARS[n&63]:"=";}return out;}
function B64_DECODE(str){str=String(str).replace(/\s+/g,"");if(str.length%4!==0)throw new Error("INVALID BASE64 LENGTH");const table=new Uint8Array(256);table.fill(255);for(let i=0;i<B64_CHARS.length;i++)table[B64_CHARS.charCodeAt(i)]=i;const out=[];for(let i=0;i<str.length;i+=4){const c1=str.charCodeAt(i),c2=str.charCodeAt(i+1),c3=str.charCodeAt(i+2),c4=str.charCodeAt(i+3);if(c1>255||c2>255||table[c1]===255||table[c2]===255)throw new Error("INVALID BASE64 DATA");const a=table[c1],b=table[c2];let third=0,fourth=0;if(str[i+2]!=="="){if(c3>255||table[c3]===255)throw new Error("INVALID BASE64 DATA");third=table[c3];}if(str[i+3]!=="="){if(c4>255||table[c4]===255)throw new Error("INVALID BASE64 DATA");fourth=table[c4];}const n=(a<<18)|(b<<12)|(third<<6)|fourth;out.push((n>>>16)&255);if(str[i+2]!=="=")out.push((n>>>8)&255);if(str[i+3]!=="=")out.push(n&255);}return out;}

const LUA_KEYWORDS=new Set(["and","break","do","else","elseif","end","false","for","function","goto","if","in","local","nil","not","or","repeat","return","then","true","until","while"]);
function MAKE_ID(used){const first="abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ";const rest="abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789";let id;do{id=first[RAND(0,first.length-1)];const len=RAND(7,13);for(let i=0;i<len;i++)id+=rest[RAND(0,rest.length-1)];}while(used.has(id)||LUA_KEYWORDS.has(id));used.add(id);return id;}
function LUA_QUOTE(t){return '"'+t.replace(/\\/g,"\\\\").replace(/"/g,'\\"').replace(/\r/g,"\\r").replace(/\n/g,"\\n").replace(/\t/g,"\\t").replace(/\0/g,"\\0")+'"';}
function SPLIT_PAYLOAD(text){const parts=[];let pos=0;while(pos<text.length){const length=RAND(25,70);parts.push(text.slice(pos,pos+length));pos+=length;}return parts;}
function LUA_ARRAY(parts){return "{"+parts.map(LUA_QUOTE).join(",")+"}"}

function MAKE_NOISE(used){
    const a=MAKE_ID(used),b=MAKE_ID(used),c=MAKE_ID(used),d=MAKE_ID(used);
    const x=RAND(11,91),y=RAND(3,29);
    return [`local ${a}=${x}`,`local ${b}=${a}*${a}+${y}`,`local ${c}=${b}-${a}`,`local ${d}=(${c}==${b}-${a})`,`if ${d} then`,`local ${a}=${b}+${c}-${c}`,`end`].join("\n");
}

function MAKE_LAYER(source,layer,isOuter){
    const used=new Set();const ID=()=>MAKE_ID(used);
    const key=RAND(17,241);
    const step=RAND(3,251);
    const encrypted=XOR_BYTES(UTF8_ENCODE(source),key,step);
    const encoded=B64_ENCODE(encrypted);
    const fragments=SPLIT_PAYLOAD(encoded);

    const a=ID(),b=ID(),c=ID(),d=ID(),e=ID(),f=ID(),g=ID(),h=ID(),i=ID(),j=ID(),
          k=ID(),m=ID(),n=ID(),o=ID(),p=ID(),q=ID(),r=ID(),s=ID(),bx=ID(),kb=ID();

    const lines=[];
    lines.push("return(function(...)");

    if(isOuter){
        lines.push("--[[");
        lines.push(RENDER("HAFIY"));
        lines.push(RENDER("ZENCRYPT"));
        lines.push("          \\_HafiyZencrypt ~ Private / Encrypted / Sealed");
        lines.push("]]--");
        lines.push('if type(typeof)~="function" then return end');
        lines.push('if type(game)=="nil" or type(workspace)=="nil" or type(task)=="nil" then return end');
        lines.push('pcall(function() if type(restorefunction)=="function" then local a=restorefunction(loadstring) if type(a)=="function" then loadstring=a end local b=restorefunction(load) if type(b)=="function" then load=b end end end)');
        lines.push('pcall(function() if type(checkcaller)=="function" and checkcaller() then error("'+TAUNT+'") end end)');
    }

    lines.push(MAKE_NOISE(used));

    lines.push(`local ${a}=${LUA_ARRAY(fragments)}`);
    lines.push(`local ${b}=table.concat(${a})`);

    lines.push(`local ${d}=${LUA_QUOTE(B64_CHARS)}`);
    lines.push(`local ${e}={}`);
    lines.push(`for ${c}=1,#${d} do`);
    lines.push(`${e}[${d}:byte(${c})]=${c}-1`);
    lines.push(`end`);

    lines.push(`local ${f}={}`);
    lines.push(`local ${g}=0`);
    lines.push(`local ${h}=0`);
    lines.push(`local ${i}=1`);
    lines.push(`for ${c}=1,#${b} do`);
    lines.push(`local ${j}=${e}[${b}:byte(${c})]`);
    lines.push(`if ${j} then`);
    lines.push(`${g}=${g}*64+${j}`);
    lines.push(`${h}=${h}+6`);
    lines.push(`while ${h}>=8 do`);
    lines.push(`${h}=${h}-8`);
    lines.push(`${f}[${i}]=math.floor(${g}/(2^${h}))%256`);
    lines.push(`${g}=${g}%(2^${h})`);
    lines.push(`${i}=${i}+1`);
    lines.push(`end`);
    lines.push(`end`);
    lines.push(`end`);

    const keyBase=RAND(31,220);
    const keyDelta=key-keyBase;
    lines.push(`local ${kb}=${keyBase}`);
    lines.push(`${kb}=${kb}+(${keyDelta})`);

    lines.push(`local ${bx}=(bit32 and bit32.bxor) or function(x,y) x=x%4294967296 y=y%4294967296 local rr,pp=0,1 for _=1,32 do local xx,yy=x%2,y%2 if xx~=yy then rr=rr+pp end x=(x-xx)/2 y=(y-yy)/2 pp=pp*2 end return rr end`);

    lines.push(`local ${k}={}`);
    lines.push(`local ${m}=${step}`);
    lines.push(`for ${c}=1,#${f} do`);
    lines.push(`${k}[${c}]=string.char(${bx}(${f}[${c}],((${kb}+(${c}-1)*${m})%256)))`);
    lines.push(`end`);

    lines.push(`local ${n}=table.concat(${k})`);

    lines.push(`local ${o},${p}=loadstring(${n})`);
    lines.push(`if type(${o})~="function" then`);
    lines.push(`error("HAFIYZ L${layer} ERROR: "..tostring(${p}),0)`);
    lines.push(`end`);

    const opaqueA=RAND(100,900),opaqueB=RAND(1000,1900);
    lines.push(`local ${q}=(${opaqueA}==${opaqueB})`);
    lines.push(`if ${q} then`);
    lines.push(`local ${r}=0`);
    lines.push(`for ${s}=1,${RAND(2,6)} do`);
    lines.push(`${r}=${r}+${s}`);
    lines.push(`end`);
    lines.push(`end`);

    lines.push(`return ${o}(...)`);
    lines.push(`end)(...)`);

    return {code:lines.join("\n"),key,step,encoded};
}

function VERIFY_LAYER(layer,expected){
    const decoded=UTF8_DECODE(XOR_BYTES(B64_DECODE(layer.encoded),layer.key,layer.step));
    if(decoded!==expected)throw new Error("LAYER CHAIN VERIFICATION FAILED");
    return true;
}

function PAD_OUTPUT(code){
    if(code.length>=MIN_SIZE) return code;
    const need=MIN_SIZE-code.length+64;
    const chars="ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";
    let pad="";
    for(let i=0;i<need;i++) pad+=chars[RAND(0,chars.length-1)];
    const idx=code.indexOf("\n");
    return code.slice(0,idx+1)+'local HZ_PAD="'+pad+'"\n'+code.slice(idx+1);
}

function BUILD_ALL(source){
    let count=1;
    let prev=MAKE_LAYER(source,count,false);
    VERIFY_LAYER(prev,source);
    while(count<LAYER_TARGET){
        const next=MAKE_LAYER(prev.code,count+1,false);
        if(next.code.length>INNER_BUDGET) break;
        VERIFY_LAYER(next,prev.code);
        prev=next;
        count++;
    }
    const L1=MAKE_LAYER(prev.code,1,true);
    VERIFY_LAYER(L1,prev.code);
    LAST_COUNT=count+1;
    return PAD_OUTPUT(L1.code);
}

function SELF_TEST(){
    const tests=["print('HAFIY')","local x=123\nprint(x)","local text='hello 😀 world'\nprint(text)","local t={1,2,3}\nfor i,v in ipairs(t) do print(v) end","local function add(a,b)\nreturn a+b\nend\nprint(add(2,3))"];
    for(const source of tests){
        const key=RAND(1,255),step=RAND(1,255);
        const enc=XOR_BYTES(UTF8_ENCODE(source),key,step);
        const b64=B64_ENCODE(enc);
        const dec=XOR_BYTES(B64_DECODE(b64),key,step);
        if(UTF8_DECODE(dec)!==source)throw new Error("SELF TEST FAILED");
    }
    return true;
}

function SHOW(message,error){const box=document.getElementById("status");box.textContent=message;box.className=error?"status error":"status";box.style.display="block";}

async function UPLOAD_PASTEFY(code){
    const res=await fetch('https://pastefy.app/api/v2/paste',{method:'POST',headers:{'Content-Type':'application/json','Accept':'application/json','Authorization':'Bearer '+PASTEFY_KEY},body:JSON.stringify({title:'HAFIYZENCRYPT_'+Date.now(),content:code,visibility:'UNLISTED'})});
    if(!res.ok)throw new Error('HTTP '+res.status);
    const d=await res.json();
    if(d&&d.success&&d.paste&&d.paste.id)return 'https://pastefy.app/'+d.paste.id+'/raw';
    throw new Error('BAD PASTEFY RESPONSE');
}
function SET_LINKS(raw){document.getElementById("rawlink").value=raw;document.getElementById("loadstring").value='(loadstring or load)(game:HttpGet("'+raw+'"))()';}
async function DO_UPLOAD(){
    SHOW("📤 UPLOADING TO PASTEFY...");
    document.getElementById("rawlink").value="UPLOADING...";
    document.getElementById("loadstring").value="";
    try{SET_LINKS(await UPLOAD_PASTEFY(LAST_OUTPUT));SHOW("✅ BUILD + UPLOAD OK");}
    catch(e){document.getElementById("rawlink").value="";document.getElementById("loadstring").value="";SHOW("✅ BUILD OK • ⚠️ UPLOAD FAILED — TAP RETRY",true);}
}
function RETRY(){if(LAST_OUTPUT)DO_UPLOAD();else SHOW("⚠️ BUILD FIRST",true);}

function FALLBACK_COPY(text,message){const area=document.createElement("textarea");area.value=text;area.style.position="fixed";area.style.left="-9999px";document.body.appendChild(area);area.select();try{document.execCommand("copy");SHOW(message);}catch(e){SHOW("❌ COPY FAILED",true);}area.remove();}
function COPY_TEXT(text,message){if(!text){SHOW("⚠️ NOTHING TO COPY",true);return;}if(navigator.clipboard&&navigator.clipboard.writeText){navigator.clipboard.writeText(text).then(()=>SHOW(message)).catch(()=>FALLBACK_COPY(text,message));}else FALLBACK_COPY(text,message);}
function COPY_OUTPUT(){COPY_TEXT(document.getElementById("output").value,"✅ OUTPUT COPIED")}
function COPY_LINK(){COPY_TEXT(document.getElementById("rawlink").value,"✅ LINK COPIED")}
function COPY_LS(){COPY_TEXT(document.getElementById("loadstring").value,"✅ LOADSTRING COPIED")}

function SAVE_OUTPUT(){
    const text=document.getElementById("output").value;
    if(!text){SHOW("⚠️ BUILD SOMETHING FIRST",true);return;}
    const blob=new Blob([text],{type:"text/plain;charset=utf-8"});
    const url=URL.createObjectURL(blob);
    const a=document.createElement("a");a.href=url;a.download="HafiyZencrypt_Protected.lua";document.body.appendChild(a);a.click();a.remove();
    setTimeout(()=>URL.revokeObjectURL(url),1000);
    SHOW("✅ LUA FILE SAVED");
}

async function BUILD(){
    const source=document.getElementById("source").value;
    if(!source.trim()){SHOW("⚠️ PASTE LUAU SOURCE FIRST",true);return;}
    try{
        SHOW("🔬 RUNNING SELF TEST...");SELF_TEST();
        SHOW("🔐 BUILDING "+LAYER_TARGET+" NESTED VM (HAFIYZENCRYPT)...");
        const output=BUILD_ALL(source);
        if(typeof output!=="string"||output.length<100)throw new Error("INVALID BUILD OUTPUT");
        LAST_OUTPUT=output;
        document.getElementById("output").value=output;
        document.getElementById("size").value=(new Blob([output]).size/1024).toFixed(2)+" KB";
        document.getElementById("layers").value=LAST_COUNT+" / "+LAYER_TARGET+" VM LAYERS → SOURCE";
        document.getElementById("panel").style.display="block";
        await DO_UPLOAD();
    }catch(error){
        console.error("HAFIYZ:",error);
        SHOW("❌ "+(error&&error.message?error.message:String(error)),true);
    }
}
try{SELF_TEST();}catch(error){console.error("HAFIYZ STARTUP TEST FAILED:",error);}
</script>
</body>
</html>