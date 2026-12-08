<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><title>PDF Pro – 75 Free Online Tools</title>
<meta name="claude:search" content="PDF Pro is an iLovePDF-style web app with 75 tools: PDF merge, split, compress, convert; image compressor, resizer, converter; AI writers; SEO, YouTube, developer tools, calculators, QR codes, resume and invoice builders. Files are processed privately in the browser.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f6f7fb;--card:#fff;--tx:#1d2330;--mu:#66708a;--bd:#e3e7f0;--ac:#e5322d;--ac2:#fff;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#12151c;--card:#1b2030;--tx:#e8ebf3;--mu:#97a0b8;--bd:#2b3248}}
:root[data-theme=dark]{color-scheme:dark;--bg:#12151c;--card:#1b2030;--tx:#e8ebf3;--mu:#97a0b8;--bd:#2b3248}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--tx);font:15px/1.5 system-ui,-apple-system,Segoe UI,Roboto,sans-serif}
header{background:var(--card);border-bottom:1px solid var(--bd);padding:14px 20px;display:flex;align-items:center;gap:10px;position:sticky;top:0;z-index:5}
header b{font-size:20px;cursor:pointer}header b span{color:var(--ac)}header i{margin-left:auto;color:var(--mu);font-size:13px;font-style:normal}
main{max-width:1100px;margin:0 auto;padding:24px 16px 60px}
.hero{text-align:center;padding:18px 0 8px}.hero h1{font-size:clamp(24px,5vw,38px);margin:0 0 6px}.hero p{color:var(--mu);margin:0 auto 16px;max-width:620px}
#q{width:100%;max-width:480px;padding:12px 16px;border-radius:30px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font-size:16px}
.chips{display:flex;flex-wrap:wrap;gap:8px;justify-content:center;margin:16px 0}
.chip{border:1px solid var(--bd);background:var(--card);color:var(--tx);padding:6px 14px;border-radius:20px;cursor:pointer;font-size:13px}.chip.on{background:var(--ac);color:#fff;border-color:var(--ac)}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(210px,1fr));gap:14px}
.card{background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:16px;cursor:pointer;transition:.15s;position:relative}.card:hover{transform:translateY(-3px);box-shadow:0 8px 22px rgba(0,0,0,.12);border-color:var(--ac)}
.card .ic{font-size:28px}.card h3{margin:8px 0 4px;font-size:16px}.card p{margin:0;color:var(--mu);font-size:13px}.card em{position:absolute;top:10px;right:12px;font-size:11px;color:var(--mu);font-style:normal}
h2.cat{margin:28px 0 12px;font-size:17px}
.panel{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:22px;max-width:760px;margin:0 auto}
.panel h1{margin:6px 0 2px;font-size:26px}.panel>p{color:var(--mu);margin:0 0 16px}
label{display:block;font-size:13px;font-weight:600;margin:12px 0 4px}
input,select,textarea{width:100%;padding:10px 12px;border-radius:10px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);font:inherit}textarea{min-height:130px;resize:vertical}input[type=checkbox]{width:auto}input[type=file]{padding:26px;border:2px dashed var(--bd);text-align:center;background:var(--bg)}
.btn{background:var(--ac);color:#fff;border:0;padding:12px 22px;border-radius:10px;font-weight:700;cursor:pointer;font-size:15px;margin:16px 8px 0 0}.btn.alt{background:#1f9d55}.btn.ghost{background:none;color:var(--tx);border:1px solid var(--bd);padding:7px 14px;margin:0 0 8px;font-weight:500}.btn:disabled{opacity:.5}
#msg{margin-top:12px;color:var(--mu);font-size:14px}#msg.err{color:var(--ac)}
#out{margin-top:14px}#out img{max-width:100%;border:1px solid var(--bd);border-radius:8px;margin-top:10px;background:#fff}#out a{color:var(--ac);display:block;margin:4px 0}
.note{font-size:12px;color:var(--mu);margin-top:18px;border-top:1px solid var(--bd);padding-top:10px}
</style></head><body>
<header><b id="logo">PDF <span>Pro</span></b><i>75 tools · files stay in your browser</i></header>
<main id="main"></main>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf-lib/1.17.1/pdf-lib.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/mammoth/1.4.2/mammoth.browser.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcode-generator/1.4.4/qrcode.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jsQR/1.4.0/jsQR.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jsbarcode/3.11.6/JsBarcode.all.min.js"></script>
<script>
try{pdfjsLib.GlobalWorkerOptions.workerSrc='https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js'}catch(e){}
const $=s=>document.querySelector(s),E=(t,c,h)=>{const e=document.createElement(t);if(c)e.className=c;if(h!=null)e.innerHTML=h;return e};
const esc=s=>String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
const buf=f=>f.arrayBuffer(),ext=(f,e)=>f.name.replace(/\.[^.]+$/,'')+e,kb=n=>(n/1024).toFixed(1)+' KB',fmt=n=>(+n).toLocaleString('en-IN',{maximumFractionDigits:2});
const cv=(w,h)=>{const c=document.createElement('canvas');c.width=w;c.height=h;return c},cb=(c,t='image/png',q=.92)=>new Promise(r=>c.toBlob(r,t,q)),bm=f=>createImageBitmap(f);
const drawB=(b,w,h,fill)=>{const c=cv(w||b.width,h||b.height),x=c.getContext('2d');if(fill){x.fillStyle=fill;x.fillRect(0,0,c.width,c.height)}x.drawImage(b,0,0,c.width,c.height);return c};
const zipf=async o=>{const z=new JSZip();o.forEach(x=>z.file(x.name,x.data));return z.generateAsync({type:'blob'})};
const each=async(files,fn)=>{const o=[];for(const f of files)o.push(await fn(f));return o.length>1?{name:'images.zip',data:await zipf(o)}:o[0]};
const pj=async f=>pdfjsLib.getDocument({data:new Uint8Array(await buf(f))}).promise;
const rp=async(pg,sc)=>{const vp=pg.getViewport({scale:sc}),c=cv(vp.width|0,vp.height|0);await pg.render({canvasContext:c.getContext('2d'),viewport:vp}).promise;return c};
const pdfOf=async f=>PDFLib.PDFDocument.load(await buf(f),{ignoreEncryption:true});
const rng=(s,n)=>{const o=[];s.split(',').forEach(x=>{const m=x.trim().match(/^(\d+)(?:-(\d+))?$/);if(m)for(let i=+m[1];i<=Math.min(+(m[2]||m[1]),n);i++)if(i>0)o.push(i-1)});return o};
const clean=s=>String(s).replace(/\t/g,'    ').replace(/[^\x20-\x7E\xA0-\xFF]/g,'?');
async function docPdf(blocks,mono){const d=await PDFLib.PDFDocument.create(),S=PDFLib.StandardFonts,F=await d.embedFont(mono?S.Courier:S.Helvetica),B=await d.embedFont(mono?S.CourierBold:S.HelveticaBold);let p=d.addPage([595,842]),y=800;
for(const b of blocks){const s=b.s||11,f=b.b?B:F,out=[];if(b.raw)out.push(clean(b.t));else{let l='';for(const w of clean(b.t).split(' ')){const t=l?l+' '+w:w;if(f.widthOfTextAtSize(t,s)>495&&l){out.push(l);l=w}else l=t}out.push(l)}
for(const l of out){if(y<50){p=d.addPage([595,842]);y=800}p.drawText(l,{x:50,y,size:s,font:f});y-=s*1.5}y-=b.g||0}return d.save()}
const docx=async P=>{const z=new JSZip(),N='<?xml version="1.0"?>';z.file('[Content_Types].xml',N+'<Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types"><Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/><Default Extension="xml" ContentType="application/xml"/><Override PartName="/word/document.xml" ContentType="application/vnd.openxmlformats-officedocument.wordprocessingml.document.main+xml"/></Types>');
z.file('_rels/.rels',N+'<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships"><Relationship Id="r1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/officeDocument" Target="word/document.xml"/></Relationships>');
z.file('word/document.xml',N+'<w:document xmlns:w="http://schemas.openxmlformats.org/wordprocessingml/2006/main"><w:body>'+P.map(p=>'<w:p><w:r><w:t xml:space="preserve">'+esc(p)+'</w:t></w:r></w:p>').join('')+'</w:body></w:document>');return z.generateAsync({type:'blob'})};
const imgPdf=async files=>{const d=await PDFLib.PDFDocument.create();for(const f of files){let im;if(f.type=='image/jpeg')im=await d.embedJpg(await buf(f));else if(f.type=='image/png')im=await d.embedPng(await buf(f));else im=await d.embedPng(await(await cb(drawB(await bm(f),0,0,'#fff'))).arrayBuffer());d.addPage([im.width,im.height]).drawImage(im,{x:0,y:0,width:im.width,height:im.height})}return{name:'images.pdf',data:await d.save()}};
const H=[];const ai=async p=>{const s=window.claude&&await window.claude.use('sample');if(!s)throw Error('AI tools work only when this page is opened inside Claude.');return (await s(p)).text.trim()};
const AI=(o,p)=>({o,r:async({v})=>({text:await ai('Reply with only the requested content, no preface or meta commentary.\n\n'+p(v))})});
const A=(k,l,d)=>[k,l,'area',d||''],X=(k,l,d)=>[k,l,'text',d||''],N=(k,l,d)=>[k,l,'number',d],S=(k,l,d,o)=>[k,l,'select',d,o];
const IMG={f:'image/*',m:1},ST=['of','is','chg'];
const calc=e=>{const s=e.replace(/\bpi\b/gi,'Math.PI').replace(/\b(asin|acos|atan|sin|cos|tan|sqrt|log|ln|abs|exp|floor|ceil|round)\(/g,(m,f)=>'Math.'+(f=='ln'?'log':f=='log'?'log10':f)+'(').replace(/\^/g,'**').replace(/(\d+)!/g,'fact($1)');
if(!/^[\d+\-*/%().,\s]*$/.test(s.replace(/Math\.(PI|asin|acos|atan|sin|cos|tan|sqrt|log10|log|abs|exp|floor|ceil|round)|fact/g,'')))throw Error('Invalid expression');return Function('fact','"use strict";return ('+s+')')(n=>{let r=1;for(let i=2;i<=n;i++)r*=i;return r})};
const U={len:{m:1,km:1e3,cm:.01,mm:.001,mi:1609.344,yd:.9144,ft:.3048,in:.0254},mass:{kg:1,g:.001,mg:1e-6,lb:.45359237,oz:.0283495,t:1000},vol:{l:1,ml:.001,gal:3.78541,cup:.236588},spd:{'m/s':1,'km/h':.277778,mph:.44704,kn:.514444},area:{'m²':1,'km²':1e6,ha:1e4,acre:4046.86,'ft²':.092903},data:{B:1,KB:1024,MB:1048576,GB:1073741824,TB:1099511627776},temp:{C:1,F:1,K:1}};
const UK=Object.values(U).flatMap(Object.keys);
const CUR={USD:1,INR:85,EUR:.92,GBP:.78,JPY:150,AED:3.67,AUD:1.52,CAD:1.37,CNY:7.2,SGD:1.35};
const cs={upper:s=>s.toUpperCase(),lower:s=>s.toLowerCase(),title:s=>s.toLowerCase().replace(/\b\w/g,c=>c.toUpperCase()),sentence:s=>s.toLowerCase().replace(/(^\s*|[.!?]\s+)([a-z])/g,(a,b,c)=>b+c.toUpperCase()),camel:s=>s.toLowerCase().replace(/[^a-z0-9]+(.)/g,(a,c)=>c.toUpperCase()),snake:s=>s.trim().toLowerCase().replace(/\s+/g,'_'),kebab:s=>s.trim().toLowerCase().replace(/\s+/g,'-')};
const STOP=new Set('the a an and or but of to in on at for with is are was were be been it this that as by from i you he she we they not have has had will can do so if its our your'.split(' '));
const words=t=>t.toLowerCase().match(/[a-z0-9\u0900-\u097F']+/g)||[];

const T=[
// PDF
['PDF to Word','📝','Extract PDF text into an editable .docx',{f:'.pdf',r:async({files})=>{const d=await pj(files[0]),P=[];for(let i=1;i<=d.numPages;i++){const t=await(await d.getPage(i)).getTextContent();let l='',y=null;t.items.forEach(it=>{const yy=it.transform[5];if(y!==null&&Math.abs(yy-y)>3){P.push(l);l=''}l+=it.str;y=yy});P.push(l,'')}return{name:ext(files[0],'.docx'),data:await docx(P),text:'Text converted (layout and images are not preserved).'}}}],
['Word to PDF','📄','Convert a .docx document to PDF (text only)',{f:'.docx',r:async({files})=>{const r=await mammoth.extractRawText({arrayBuffer:await buf(files[0])});return{name:ext(files[0],'.pdf'),data:await docPdf(r.value.split('\n').map(t=>({t})))}}}],
['PDF to JPG','🖼️','Turn every PDF page into a JPG (ZIP)',{f:'.pdf',o:[S('s','Quality','2',['1','1.5','2','3'])],r:async({files,v})=>{const d=await pj(files[0]),o=[];for(let i=1;i<=d.numPages;i++)o.push({name:`page-${i}.jpg`,data:await cb(await rp(await d.getPage(i),+v.s),'image/jpeg',.92)});return{name:ext(files[0],'-jpg.zip'),data:await zipf(o)}}}],
['JPG to PDF','🧾','Combine JPG images into one PDF',{f:'image/jpeg',m:1,r:({files})=>imgPdf(files)}],
['Merge PDF','🔗','Join multiple PDFs into one',{f:'.pdf',m:1,r:async({files})=>{if(files.length<2)throw Error('Select at least 2 PDFs');const o=await PDFLib.PDFDocument.create();for(const f of files){const d=await pdfOf(f);(await o.copyPages(d,d.getPageIndices())).forEach(p=>o.addPage(p))}return{name:'merged.pdf',data:await o.save()}}}],
['Split PDF','✂️','Extract page ranges, or split every page',{f:'.pdf',o:[X('r','Pages (e.g. 1-3,5) – leave blank to split every page into a ZIP')],r:async({files,v})=>{const d=await pdfOf(files[0]),n=d.getPageCount(),mk=async a=>{const o=await PDFLib.PDFDocument.create();(await o.copyPages(d,a)).forEach(p=>o.addPage(p));return o.save()};
if(v.r.trim()){const a=rng(v.r,n);if(!a.length)throw Error('Invalid page range');return{name:ext(files[0],'-split.pdf'),data:await mk(a)}}const o=[];for(let i=0;i<n;i++)o.push({name:`page-${i+1}.pdf`,data:await mk([i])});return{name:ext(files[0],'-pages.zip'),data:await zipf(o)}}}],
['Compress PDF','🗜️','Shrink PDF size (pages become images)',{f:'.pdf',o:[S('q','Quality','60',['40','60','80']),S('s','Resolution','1.2',['1','1.2','1.5'])],r:async({files,v})=>{const d=await pj(files[0]),o=await PDFLib.PDFDocument.create();for(let i=1;i<=d.numPages;i++){const pg=await d.getPage(i),v1=pg.getViewport({scale:1}),im=await o.embedJpg(await(await cb(await rp(pg,+v.s),'image/jpeg',v.q/100)).arrayBuffer());o.addPage([v1.width,v1.height]).drawImage(im,{x:0,y:0,width:v1.width,height:v1.height})}const b=await o.save();return{name:ext(files[0],'-compressed.pdf'),data:b,text:`${kb(files[0].size)} → ${kb(b.length)}. Text in the output is not selectable. If it came out larger, your PDF was already optimised.`}}}],
['Rotate PDF','🔄','Rotate all or selected pages',{f:'.pdf',o:[S('a','Angle','90',['90','180','270']),X('r','Pages (blank = all)')],r:async({files,v})=>{const d=await pdfOf(files[0]),n=d.getPageCount(),a=v.r.trim()?rng(v.r,n):[...Array(n).keys()];a.forEach(i=>{const p=d.getPage(i);p.setRotation(PDFLib.degrees((p.getRotation().angle+ +v.a)%360))});return{name:ext(files[0],'-rotated.pdf'),data:await d.save()}}}],
['Protect PDF','🔒','Add a password to a PDF',{r:async()=>({text:'Password encryption cannot be done safely in the browser with the libraries available here. It needs a server-side tool (qpdf / Acrobat). Use "Unlock PDF" to remove restrictions.'})}],
['Unlock PDF','🔓','Remove owner restrictions (no open-password cracking)',{f:'.pdf',r:async({files})=>({name:ext(files[0],'-unlocked.pdf'),data:await(await pdfOf(files[0])).save(),text:'Restrictions removed. PDFs that need a password to open cannot be unlocked.'})}],
// Image
['Image Compressor','📉','Reduce image file size',{...IMG,o:[N('q','Quality %',70)],r:({files,v})=>each(files,async f=>({name:ext(f,'-min.jpg'),data:await cb(drawB(await bm(f),0,0,'#fff'),'image/jpeg',v.q/100)}))}],
['Image Resizer','📐','Resize by width/height (keeps ratio)',{...IMG,o:[N('w','Width px'),N('h','Height px')],r:({files,v})=>each(files,async f=>{const b=await bm(f);let w=+v.w,h=+v.h;if(w&&!h)h=Math.round(b.height*w/b.width);else if(h&&!w)w=Math.round(b.width*h/b.height);else if(!w)throw Error('Enter width or height');return{name:ext(f,'-resized.png'),data:await cb(drawB(b,w,h))}})}],
['Image Cropper','🔲','Crop a rectangle by pixels',{...IMG,o:[N('x','X',0),N('y','Y',0),N('w','Width'),N('h','Height')],r:({files,v})=>each(files,async f=>{const b=await bm(f),w=+v.w||b.width,h=+v.h||b.height,c=cv(w,h);c.getContext('2d').drawImage(b,+v.x,+v.y,w,h,0,0,w,h);return{name:ext(f,'-crop.png'),data:await cb(c)}})}],
['Background Remover','🪄','Removes plain/solid backgrounds (not AI cut-out)',{...IMG,o:[N('t','Tolerance (10-120)',50)],r:({files,v})=>each(files,async f=>{const c=drawB(await bm(f)),x=c.getContext('2d'),w=c.width,h=c.height,im=x.getImageData(0,0,w,h),d=im.data,cn=[0,(w-1)*4,(h-1)*w*4,(h*w-1)*4],bg=[0,1,2].map(k=>cn.reduce((s,p)=>s+d[p+k],0)/4),t=+v.t;for(let i=0;i<d.length;i+=4){const e=Math.hypot(d[i]-bg[0],d[i+1]-bg[1],d[i+2]-bg[2]);if(e<t)d[i+3]=0;else if(e<t+25)d[i+3]=255*(e-t)/25}x.putImageData(im,0,0);return{name:ext(f,'-nobg.png'),data:await cb(c)}})}],
['JPG to PNG','🔁','Convert JPG to PNG',{f:'image/jpeg',m:1,r:({files})=>each(files,async f=>({name:ext(f,'.png'),data:await cb(drawB(await bm(f)))}))}],
['PNG to JPG','🔁','Convert PNG to JPG',{f:'image/png',m:1,r:({files})=>each(files,async f=>({name:ext(f,'.jpg'),data:await cb(drawB(await bm(f),0,0,'#fff'),'image/jpeg',.92)}))}],
['WebP Converter','🌐','Convert images to WebP',{...IMG,o:[N('q','Quality %',85)],r:({files,v})=>each(files,async f=>({name:ext(f,'.webp'),data:await cb(drawB(await bm(f)),'image/webp',v.q/100)}))}],
['Image to PDF','📑','Any images into one PDF',{...IMG,r:({files})=>imgPdf(files)}],
['Image Watermark','💧','Add a text watermark',{...IMG,o:[X('t','Watermark text','© My Brand'),N('s','Size %',6),N('a','Opacity %',40),S('p','Position','tile',['tile','center','bottom-right'])],r:({files,v})=>each(files,async f=>{const c=drawB(await bm(f)),x=c.getContext('2d'),fs=c.width*v.s/100;x.font=`bold ${fs}px sans-serif`;x.fillStyle='#fff';x.strokeStyle='#000';x.lineWidth=fs/14;x.globalAlpha=v.a/100;const dr=(X0,Y0,rot)=>{x.save();x.translate(X0,Y0);x.rotate(rot);x.textAlign='center';x.strokeText(v.t,0,0);x.fillText(v.t,0,0);x.restore()};
if(v.p=='tile'){const sx=x.measureText(v.t).width*1.6;for(let yy=fs*2;yy<c.height+sx;yy+=fs*4)for(let xx=0;xx<c.width+sx;xx+=sx)dr(xx,yy,-.5)}else if(v.p=='center')dr(c.width/2,c.height/2,-.4);else{x.textAlign='right';x.strokeText(v.t,c.width-fs/2,c.height-fs/2);x.fillText(v.t,c.width-fs/2,c.height-fs/2)}return{name:ext(f,'-wm.png'),data:await cb(c)}})}],
['AI Image Enhancer','✨','2× upscale + contrast & sharpening (local, not generative)',{...IMG,r:({files})=>each(files,async f=>{const b=await bm(f),k=Math.min(2,4096/Math.max(b.width,b.height)),c=cv(b.width*k|0,b.height*k|0),x=c.getContext('2d');x.imageSmoothingQuality='high';x.filter='contrast(1.08) saturate(1.12) brightness(1.03)';x.drawImage(b,0,0,c.width,c.height);x.filter='none';const im=x.getImageData(0,0,c.width,c.height),d=im.data,o=new Uint8ClampedArray(d),w=c.width,h=c.height;for(let y=1;y<h-1;y++)for(let i=1;i<w-1;i++)for(let q=0;q<3;q++){const p=(y*w+i)*4+q;d[p]=o[p]+.5*(4*o[p]-o[p-4]-o[p+4]-o[p-w*4]-o[p+w*4])}x.putImageData(im,0,0);return{name:ext(f,'-enhanced.png'),data:await cb(c)}})}],
// AI
['AI Chatbot','💬','Chat with Claude (conversation kept until you reset)',{o:[A('t','Your message'),['n','Start a new chat','check']],r:async({v})=>{if(v.n)H.length=0;if(!v.t.trim())throw Error('Type a message');H.push({role:'user',content:v.t});const r=await ai(H);H.push({role:'assistant',content:r});return{text:H.map(m=>(m.role=='user'?'You: ':'AI: ')+m.content).join('\n\n')}}}],
['AI Text Generator','🧠','Generate text from a prompt',AI([A('p','What should I write?'),S('t','Tone','neutral',['neutral','formal','friendly','persuasive','humorous']),S('l','Length','medium',['short','medium','long'])],v=>`Write a ${v.l} ${v.t} text: ${v.p}`)],
['AI Essay Writer','🎓','Structured essays on any topic',AI([X('p','Topic'),N('w','Words',500),S('l','Level','college',['school','college','academic'])],v=>`Write a ${v.l}-level essay of about ${v.w} words on: ${v.p}. Include intro, body paragraphs and conclusion.`)],
['AI Blog Writer','✍️','SEO-friendly blog posts',AI([X('p','Blog topic'),X('k','Keywords (comma separated)'),N('w','Words',800),S('t','Tone','friendly',['friendly','professional','witty'])],v=>`Write an SEO-friendly ${v.t} blog post (~${v.w} words) with title, headings and conclusion. Topic: ${v.p}. Keywords: ${v.k}.`)],
['AI Email Writer','✉️','Draft professional emails',AI([A('p','What is the email about? Include key details'),S('t','Tone','professional',['professional','friendly','firm','apologetic'])],v=>`Write a ${v.t} email with a subject line. Details: ${v.p}`)],
['AI Text Summarizer','📋','Summarise long text',AI([A('t','Paste text',''),S('l','Style','bullets',['bullets','short paragraph','one line'])],v=>`S
