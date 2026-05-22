[index.html.html](https://github.com/user-attachments/files/28138357/index.html.html)
<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chex tili — 500 ta so'z</title>
<style>
  *{box-sizing:border-box;margin:0;padding:0}
  body{font-family:'Segoe UI',system-ui,sans-serif;background:#f8f7f4;color:#1a1a1a;min-height:100vh}
  header{background:#fff;border-bottom:1px solid #e5e5e5;padding:16px 24px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px;position:sticky;top:0;z-index:100}
  h1{font-size:20px;font-weight:600;color:#1a1a1a}
  .subtitle{font-size:13px;color:#888;margin-top:2px}
  .controls{display:flex;gap:8px;flex-wrap:wrap;align-items:center}
  input[type=text]{padding:8px 14px;border:1px solid #ddd;border-radius:8px;font-size:14px;width:220px;outline:none;background:#fafafa}
  input[type=text]:focus{border-color:#1D9E75;background:#fff}
  select{padding:8px 12px;border:1px solid #ddd;border-radius:8px;font-size:14px;background:#fafafa;outline:none;cursor:pointer}
  select:focus{border-color:#1D9E75}
  .stats{display:flex;gap:16px;padding:12px 24px;background:#fff;border-bottom:1px solid #e5e5e5;font-size:13px;color:#666;flex-wrap:wrap}
  .stat{display:flex;align-items:center;gap:6px}
  .stat-num{font-weight:600;color:#1a1a1a;font-size:15px}
  .cat-bar{display:flex;gap:6px;padding:12px 24px;background:#fff;border-bottom:1px solid #e5e5e5;overflow-x:auto;white-space:nowrap}
  .cat-btn{padding:5px 14px;border-radius:20px;border:1px solid #ddd;background:#fff;font-size:13px;cursor:pointer;color:#555;transition:all .15s;white-space:nowrap}
  .cat-btn:hover{background:#f0f0f0}
  .cat-btn.active{background:#1D9E75;color:#fff;border-color:#1D9E75}
  main{padding:20px 24px}
  .grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(200px,1fr));gap:10px}
  .word-card{background:#fff;border:1px solid #e8e8e8;border-radius:10px;padding:14px 16px;cursor:pointer;transition:all .15s;position:relative}
  .word-card:hover{border-color:#1D9E75;transform:translateY(-1px)}
  .word-card.known{border-left:3px solid #1D9E75}
  .word-card.learning{border-left:3px solid #EF9F27}
  .cz-word{font-size:16px;font-weight:600;color:#1a1a1a;margin-bottom:4px}
  .uz-word{font-size:13px;color:#1D9E75;font-weight:500;margin-bottom:3px}
  .ru-word{font-size:12px;color:#888}
  .cat-label{position:absolute;top:10px;right:10px;font-size:10px;padding:2px 7px;border-radius:10px;font-weight:500}
  .cat-salomlashuv{background:#E1F5EE;color:#0F6E56}
  .cat-raqamlar{background:#EEEDFE;color:#3C3489}
  .cat-ranglar{background:#FAEEDA;color:#633806}
  .cat-oila{background:#FBEAF0;color:#72243E}
  .cat-ovqat{background:#EAF3DE;color:#27500A}
  .cat-hayvonlar{background:#FCEBEB;color:#791F1F}
  .cat-tabiat{background:#E6F1FB;color:#0C447C}
  .cat-uy{background:#F1EFE8;color:#444441}
  .cat-kiyim{background:#FBEAF0;color:#4B1528}
  .cat-sport{background:#E1F5EE;color:#085041}
  .cat-transport{background:#FAEEDA;color:#412402}
  .cat-maktab{background:#EEEDFE;color:#26215C}
  .cat-ish{background:#EAF3DE;color:#173404}
  .cat-vaqt{background:#E6F1FB;color:#042C53}
  .cat-fe'llar{background:#FCEBEB;color:#501313}
  .cat-sifatlar{background:#F1EFE8;color:#2C2C2A}
  .cat-shahar{background:#FAEEDA;color:#633806}
  .cat-sog'liq{background:#E1F5EE;color:#04342C}
  .cat-sayohat{background:#EEEDFE;color:#3C3489}
  .cat-boshqa{background:#F1EFE8;color:#5F5E5A}
  .example{font-size:11px;color:#aaa;margin-top:5px;font-style:italic;display:none}
  .word-card.expanded .example{display:block}
  .word-card.expanded{border-color:#1D9E75}
  .mark-btns{display:none;gap:6px;margin-top:10px}
  .word-card.expanded .mark-btns{display:flex}
  .mbtn{padding:4px 10px;border-radius:6px;border:1px solid #ddd;font-size:12px;cursor:pointer;background:#f8f8f8}
  .mbtn-known{color:#0F6E56;border-color:#5DCAA5}
  .mbtn-known:hover{background:#E1F5EE}
  .mbtn-learning{color:#854F0B;border-color:#EF9F27}
  .mbtn-learning:hover{background:#FAEEDA}
  .mbtn-reset{color:#888}
  .mbtn-reset:hover{background:#f0f0f0}
  .empty{text-align:center;padding:60px 20px;color:#aaa;font-size:15px}
  .progress-wrap{background:#e8e8e8;border-radius:4px;height:6px;margin-bottom:16px;overflow:hidden}
  .progress-fill{height:100%;background:linear-gradient(90deg,#1D9E75,#5DCAA5);border-radius:4px;transition:width .4s}
  .mode-btns{display:flex;gap:6px}
  .mode-btn{padding:7px 14px;border:1px solid #ddd;border-radius:8px;background:#fff;font-size:13px;cursor:pointer;color:#555}
  .mode-btn.active{background:#1a1a1a;color:#fff;border-color:#1a1a1a}
  .list-view .grid{grid-template-columns:1fr}
  .list-view .word-card{display:flex;align-items:center;gap:16px;padding:10px 16px}
  .list-view .cz-word{font-size:15px;min-width:140px}
  .list-view .uz-word{font-size:13px;min-width:140px;margin:0}
  .list-view .ru-word{font-size:12px;color:#aaa;flex:1}
  .list-view .cat-label{position:static;margin-left:auto}
  .list-view .example,.list-view .mark-btns{display:none!important}
  .count-badge{background:#f0f0f0;color:#666;padding:2px 8px;border-radius:10px;font-size:12px;margin-left:6px}
  @media(max-width:600px){
    header{padding:12px 16px}
    .controls{flex-direction:column;align-items:flex-start}
    input[type=text]{width:100%}
    main{padding:12px 16px}
    .cat-bar,.stats{padding:10px 16px}
  }
</style>
</head>
<body>

<header>
  <div>
    <h1>Chex tili — 500 ta so'z</h1>
    <div class="subtitle">A1–A2 daraja &bull; O'zbek &amp; Rus tarjimalar</div>
  </div>
  <div class="controls">
    <input type="text" id="search" placeholder="Qidirish..." oninput="render()">
    <select id="sort" onchange="render()">
      <option value="default">Tartib: standart</option>
      <option value="az">A→Z (Chex)</option>
      <option value="known">Birinchi: bilgan</option>
      <option value="learning">Birinchi: o'rganayotgan</option>
    </select>
    <div class="mode-btns">
      <button class="mode-btn active" id="btn-grid" onclick="setMode('grid')">&#9632; Grid</button>
      <button class="mode-btn" id="btn-list" onclick="setMode('list')">&#9776; List</button>
    </div>
  </div>
</header>

<div class="stats">
  <div class="stat">Jami: <span class="stat-num" id="s-total">500</span></div>
  <div class="stat">&#9989; Bilganlar: <span class="stat-num" id="s-known">0</span></div>
  <div class="stat">&#128218; O'rganayotgan: <span class="stat-num" id="s-learning">0</span></div>
  <div class="stat">Ko'rsatilmoqda: <span class="stat-num" id="s-shown">500</span></div>
</div>

<div style="padding:12px 24px;background:#fff;border-bottom:1px solid #e5e5e5">
  <div class="progress-wrap"><div class="progress-fill" id="progress" style="width:0%"></div></div>
  <div style="font-size:12px;color:#888;text-align:right" id="progress-text">0 / 500 o'zlashtirildi</div>
</div>

<div class="cat-bar" id="cat-bar"></div>

<main>
  <div class="grid" id="grid"></div>
  <div class="empty" id="empty" style="display:none">Hech narsa topilmadi</div>
</main>

<script>
const vocab = [
  {cz:"Ahoj",uz:"Salom",ru:"Привет",cat:"salomlashuv",ex:"Ahoj! Jak se máš? — Salom! Qandaysan?"},
  {cz:"Dobrý den",uz:"Xayrli kun",ru:"Добрый день",cat:"salomlashuv",ex:"Dobrý den! Čím mohu pomoci? — Xayrli kun! Qanday yordam bera olaman?"},
  {cz:"Dobré ráno",uz:"Xayrli tong",ru:"Доброе утро",cat:"salomlashuv",ex:"Dobré ráno! Jak jsi spal? — Xayrli tong! Qanday uxlading?"},
  {cz:"Dobrý večer",uz:"Xayrli kech",ru:"Добрый вечер",cat:"salomlashuv",ex:"Dobrý večer, vítejte! — Xayrli kech, xush kelibsiz!"},
  {cz:"Dobrou noc",uz:"Xayrli tun",ru:"Спокойной ночи",cat:"salomlashuv",ex:"Dobrou noc, spi dobře! — Xayrli tun, yaxshi uxla!"},
  {cz:"Na shledanou",uz:"Xayr",ru:"До свидания",cat:"salomlashuv",ex:"Na shledanou, mějte se! — Xayr, o'zingizga qarang!"},
  {cz:"Čau",uz:"Bye",ru:"Пока",cat:"salomlashuv",ex:"Čau, uvidíme se zítra! — Bye, ertaga ko'rishguncha!"},
  {cz:"Děkuji",uz:"Rahmat",ru:"Спасибо",cat:"salomlashuv",ex:"Děkuji za pomoc! — Yordam uchun rahmat!"},
  {cz:"Prosím",uz:"Iltimos / Rica",ru:"Пожалуйста",cat:"salomlashuv",ex:"Prosím, pomozil mi. — Iltimos, yordam bering."},
  {cz:"Omlouvám se",uz:"Kechirasiz",ru:"Извините",cat:"salomlashuv",ex:"Omlouvám se za zpoždění. — Kechikganimdan kechirasiz."},
  {cz:"Promiňte",uz:"Uzr",ru:"Простите",cat:"salomlashuv",ex:"Promiňte, nevím. — Uzr, bilmayman."},
  {cz:"Ano",uz:"Ha",ru:"Да",cat:"salomlashuv",ex:"Ano, rozumím. — Ha, tushundim."},
  {cz:"Ne",uz:"Yo'q",ru:"Нет",cat:"salomlashuv",ex:"Ne, nemám čas. — Yo'q, vaqtim yo'q."},
  {cz:"Možná",uz:"Balki",ru:"Может быть",cat:"salomlashuv",ex:"Možná přijdu. — Balki kelaman."},
  {cz:"Nevím",uz:"Bilmayman",ru:"Не знаю",cat:"salomlashuv",ex:"Nevím, kde je. — Qayerdaligini bilmayman."},
  {cz:"Rozumím",uz:"Tushundim",ru:"Понимаю",cat:"salomlashuv",ex:"Rozumím, díky. — Tushundim, rahmat."},
  {cz:"Nerozumím",uz:"Tushunmadim",ru:"Не понимаю",cat:"salomlashuv",ex:"Nerozumím česky. — Chex tilini tushunmayman."},
  {cz:"Jak se jmenuješ?",uz:"Isming nima?",ru:"Как тебя зовут?",cat:"salomlashuv",ex:"Jak se jmenuješ? — Jmenuji se... — Isming nima? — Mening ismim..."},
  {cz:"Jmenuji se",uz:"Mening ismim",ru:"Меня зовут",cat:"salomlashuv",ex:"Jmenuji se Alisher. — Mening ismim Alisher."},
  {cz:"Těší mě",uz:"Tanishganimdan xursandman",ru:"Приятно познакомиться",cat:"salomlashuv",ex:"Těší mě, Alisher! — Tanishganimdan xursandman, Alisher!"},
  {cz:"Jak se máš?",uz:"Qandaysan?",ru:"Как дела?",cat:"salomlashuv",ex:"Ahoj, jak se máš? — Salom, qandaysan?"},
  {cz:"Mám se dobře",uz:"Yaxshiman",ru:"У меня всё хорошо",cat:"salomlashuv",ex:"Mám se dobře, díky! — Yaxshiman, rahmat!"},
  {cz:"Co děláš?",uz:"Nima qilyapsan?",ru:"Что делаешь?",cat:"salomlashuv",ex:"Co děláš dnes večer? — Bu kech nima qilyapsan?"},
  {cz:"Mluvíš česky?",uz:"Chex tilida gaplashasizmi?",ru:"Говоришь по-чешски?",cat:"salomlashuv",ex:"Mluvíš česky? Trochu. — Chex tilida gaplashasizmi? Ozgina."},
  {cz:"Odkud jsi?",uz:"Qaerdansiz?",ru:"Откуда ты?",cat:"salomlashuv",ex:"Odkud jsi? — Jsem z Uzbekistánu. — Qaerdansiz? — Men O'zbekistondan."},

  {cz:"jedna",uz:"bir (1)",ru:"один",cat:"raqamlar",ex:"Jedna hodina. — Bir soat."},
  {cz:"dva",uz:"ikki (2)",ru:"два",cat:"raqamlar",ex:"Dva dny. — Ikki kun."},
  {cz:"tři",uz:"uch (3)",ru:"три",cat:"raqamlar",ex:"Tři přátelé. — Uch do'st."},
  {cz:"čtyři",uz:"to'rt (4)",ru:"четыре",cat:"raqamlar",ex:"Čtyři roční období. — To'rt fasl."},
  {cz:"pět",uz:"besh (5)",ru:"пять",cat:"raqamlar",ex:"Pět minut. — Besh daqiqa."},
  {cz:"šest",uz:"olti (6)",ru:"шесть",cat:"raqamlar",ex:"Šest hodin. — Olti soat."},
  {cz:"sedm",uz:"yetti (7)",ru:"семь",cat:"raqamlar",ex:"Sedm dní v týdnu. — Haftada yetti kun."},
  {cz:"osm",uz:"sakkiz (8)",ru:"восемь",cat:"raqamlar",ex:"Osm hodin večer. — Kechki sakkiz."},
  {cz:"devět",uz:"to'qqiz (9)",ru:"девять",cat:"raqamlar",ex:"Devět měsíců. — To'qqiz oy."},
  {cz:"deset",uz:"o'n (10)",ru:"десять",cat:"raqamlar",ex:"Deset korun. — O'n krona."},
  {cz:"jedenáct",uz:"o'n bir (11)",ru:"одиннадцать",cat:"raqamlar",ex:"Jedenáct žáků. — O'n bir o'quvchi."},
  {cz:"dvanáct",uz:"o'n ikki (12)",ru:"двенадцать",cat:"raqamlar",ex:"Dvanáct měsíců. — O'n ikki oy."},
  {cz:"dvacet",uz:"yigirma (20)",ru:"двадцать",cat:"raqamlar",ex:"Dvacet let. — Yigirma yil."},
  {cz:"třicet",uz:"o'ttiz (30)",ru:"тридцать",cat:"raqamlar",ex:"Třicet stupňů. — O'ttiz daraja."},
  {cz:"čtyřicet",uz:"qirq (40)",ru:"сорок",cat:"raqamlar",ex:"Čtyřicet minut. — Qirq daqiqa."},
  {cz:"padesát",uz:"ellik (50)",ru:"пятьдесят",cat:"raqamlar",ex:"Padesát korun. — Ellik krona."},
  {cz:"sto",uz:"yuz (100)",ru:"сто",cat:"raqamlar",ex:"Sto let. — Yuz yil."},
  {cz:"tisíc",uz:"ming (1000)",ru:"тысяча",cat:"raqamlar",ex:"Tisíc korun. — Ming krona."},
  {cz:"první",uz:"birinchi",ru:"первый",cat:"raqamlar",ex:"První den. — Birinchi kun."},
  {cz:"druhý",uz:"ikkinchi",ru:"второй",cat:"raqamlar",ex:"Druhý pokus. — Ikkinchi urinish."},
  {cz:"třetí",uz:"uchinchi",ru:"третий",cat:"raqamlar",ex:"Třetí miesto. — Uchinchi o'rin."},

  {cz:"červená",uz:"qizil",ru:"красный",cat:"ranglar",ex:"Červená růže. — Qizil atirgul."},
  {cz:"modrá",uz:"ko'k",ru:"синий",cat:"ranglar",ex:"Modré nebe. — Ko'k osmon."},
  {cz:"zelená",uz:"yashil",ru:"зелёный",cat:"ranglar",ex:"Zelená tráva. — Yashil o't."},
  {cz:"žlutá",uz:"sariq",ru:"жёлтый",cat:"ranglar",ex:"Žluté slunce. — Sariq quyosh."},
  {cz:"bílá",uz:"oq",ru:"белый",cat:"ranglar",ex:"Bílá stránka. — Oq sahifa."},
  {cz:"černá",uz:"qora",ru:"чёрный",cat:"ranglar",ex:"Černé auto. — Qora mashina."},
  {cz:"šedá",uz:"kulrang",ru:"серый",cat:"ranglar",ex:"Šedé mraky. — Kulrang bulutlar."},
  {cz:"hnědá",uz:"jigarrang",ru:"коричневый",cat:"ranglar",ex:"Hnědý chléb. — Jigarrang non."},
  {cz:"oranžová",uz:"to'q sariq",ru:"оранжевый",cat:"ranglar",ex:"Oranžová mrkev. — To'q sariq sabzi."},
  {cz:"růžová",uz:"pushti",ru:"розовый",cat:"ranglar",ex:"Růžové květy. — Pushti gullar."},
  {cz:"fialová",uz:"binafsha",ru:"фиолетовый",cat:"ranglar",ex:"Fialová barva. — Binafsha rang."},
  {cz:"světlá",uz:"och rang",ru:"светлый",cat:"ranglar",ex:"Světlá barva. — Och rang."},
  {cz:"tmavá",uz:"to'q rang",ru:"тёмный",cat:"ranglar",ex:"Tmavá barva. — To'q rang."},

  {cz:"matka",uz:"ona",ru:"мама",cat:"oila",ex:"Moje matka je učitelka. — Onam o'qituvchi."},
  {cz:"otec",uz:"ota",ru:"папа",cat:"oila",ex:"Můj otec pracuje. — Otam ishlaydi."},
  {cz:"bratr",uz:"aka/uka",ru:"брат",cat:"oila",ex:"Mám jednoho bratra. — Mening bitta ukam bor."},
  {cz:"sestra",uz:"opa/singil",ru:"сестра",cat:"oila",ex:"Moje sestra je mladá. — Singlim yosh."},
  {cz:"babička",uz:"buvi",ru:"бабушка",cat:"oila",ex:"Babička peče koláče. — Buvi pirog pishiradi."},
  {cz:"dědeček",uz:"bobo",ru:"дедушка",cat:"oila",ex:"Dědeček čte noviny. — Bobo gazeta o'qiydi."},
  {cz:"syn",uz:"o'g'il",ru:"сын",cat:"oila",ex:"Náš syn je chytrý. — Bizning o'g'limiz aqlli."},
  {cz:"dcera",uz:"qiz",ru:"дочь",cat:"oila",ex:"Moje dcera zpívá. — Qizim qo'shiq aytadi."},
  {cz:"manžel",uz:"er",ru:"муж",cat:"oila",ex:"Můj manžel vaří. — Erim ovqat pishiradi."},
  {cz:"manželka",uz:"xotin",ru:"жена",cat:"oila",ex:"Moje manželka pracuje. — Xotinim ishlaydi."},
  {cz:"přítel",uz:"do'st (erkak)",ru:"друг",cat:"oila",ex:"Můj přítel hraje fotbal. — Do'stim futbol o'ynaydi."},
  {cz:"přítelkyně",uz:"do'st (qiz)",ru:"подруга",cat:"oila",ex:"Moje přítelkyně zpívá. — Do'stimiz qo'shiq aytadi."},
  {cz:"dítě",uz:"bola",ru:"ребёнок",cat:"oila",ex:"Malé dítě spí. — Kichkina bola uxlaydi."},
  {cz:"rodina",uz:"oila",ru:"семья",cat:"oila",ex:"Moje rodina je velká. — Mening oilam katta."},
  {cz:"strýc",uz:"amaki/tog'a",ru:"дядя",cat:"oila",ex:"Strýc bydlí v Praze. — Amaki Pragada yashaydi."},
  {cz:"teta",uz:"xola/amma",ru:"тётя",cat:"oila",ex:"Teta přijela. — Xola keldi."},
  {cz:"synovec",uz:"jiyan (o'g'il)",ru:"племянник",cat:"oila",ex:"Můj synovec je student. — Jiyanim talaba."},
  {cz:"neteř",uz:"jiyan (qiz)",ru:"племянница",cat:"oila",ex:"Neteř tančí. — Jiyan (qiz) raqs tushadi."},
  {cz:"soused",uz:"qo'shni",ru:"сосед",cat:"oila",ex:"Dobrý soused. — Yaxshi qo'shni."},
  {cz:"příbuzní",uz:"qarindoshlar",ru:"родственники",cat:"oila",ex:"Moji příbuzní žijí daleko. — Qarindoshlarim uzoqda yashaydi."},

  {cz:"chléb",uz:"non",ru:"хлеб",cat:"ovqat",ex:"Čerstvý chléb. — Yangi non."},
  {cz:"voda",uz:"suv",ru:"вода",cat:"ovqat",ex:"Sklenice vody. — Bir stakan suv."},
  {cz:"mléko",uz:"sut",ru:"молоко",cat:"ovqat",ex:"Šálek mléka. — Bir piyola sut."},
  {cz:"káva",uz:"qahva",ru:"кофе",cat:"ovqat",ex:"Černá káva. — Qora qahva."},
  {cz:"čaj",uz:"choy",ru:"чай",cat:"ovqat",ex:"Zelený čaj. — Yashil choy."},
  {cz:"polévka",uz:"sho'rva",ru:"суп",cat:"ovqat",ex:"Teplá polévka. — Issiq sho'rva."},
  {cz:"maso",uz:"go'sht",ru:"мясо",cat:"ovqat",ex:"Hovězí maso. — Mol go'shti."},
  {cz:"ryba",uz:"baliq",ru:"рыба",cat:"ovqat",ex:"Pečená ryba. — Qovurilgan baliq."},
  {cz:"sýr",uz:"pishloq",ru:"сыр",cat:"ovqat",ex:"Francouzský sýr. — Fransuz pishlog'i."},
  {cz:"vejce",uz:"tuxum",ru:"яйцо",cat:"ovqat",ex:"Dvě vejce. — Ikki tuxum."},
  {cz:"máslo",uz:"sariyog'",ru:"масло",cat:"ovqat",ex:"Máslo na chléb. — Nonga sariyog'."},
  {cz:"ovoce",uz:"meva",ru:"фрукты",cat:"ovqat",ex:"Čerstvé ovoce. — Yangi meva."},
  {cz:"zelenina",uz:"sabzavot",ru:"овощи",cat:"ovqat",ex:"Čerstvá zelenina. — Yangi sabzavot."},
  {cz:"jablko",uz:"olma",ru:"яблоко",cat:"ovqat",ex:"Červené jablko. — Qizil olma."},
  {cz:"banán",uz:"banan",ru:"банан",cat:"ovqat",ex:"Zralý banán. — Pishgan banan."},
  {cz:"pomeranč",uz:"apelsin",ru:"апельсин",cat:"ovqat",ex:"Džus z pomeranče. — Apelsin sharbati."},
  {cz:"brambory",uz:"kartoshka",ru:"картофель",cat:"ovqat",ex:"Vařené brambory. — Qaynatilgan kartoshka."},
  {cz:"mrkev",uz:"sabzi",ru:"морковь",cat:"ovqat",ex:"Oranžová mrkev. — To'q sariq sabzi."},
  {cz:"rajče",uz:"pomidor",ru:"помидор",cat:"ovqat",ex:"Sladké rajče. — Shirin pomidor."},
  {cz:"rýže",uz:"guruch",ru:"рис",cat:"ovqat",ex:"Vařená rýže. — Qaynatilgan guruch."},
  {cz:"těstoviny",uz:"makaron",ru:"макароны",cat:"ovqat",ex:"Italské těstoviny. — Italyan makaroni."},
  {cz:"cukr",uz:"shakar",ru:"сахар",cat:"ovqat",ex:"Trochu cukru. — Ozgina shakar."},
  {cz:"sůl",uz:"tuz",ru:"соль",cat:"ovqat",ex:"Přidej trochu soli. — Ozgina tuz qo'sh."},
  {cz:"olej",uz:"yog'",ru:"масло (раст.)",cat:"ovqat",ex:"Slunečnicový olej. — Kungaboqar yog'i."},
  {cz:"pivo",uz:"pivo",ru:"пиво",cat:"ovqat",ex:"České pivo je skvělé. — Chex pivosi ajoyib."},

  {cz:"pes",uz:"it",ru:"собака",cat:"hayvonlar",ex:"Náš pes se jmenuje Rex. — Itimizning ismi Rex."},
  {cz:"kočka",uz:"mushuk",ru:"кошка",cat:"hayvonlar",ex:"Černá kočka. — Qora mushuk."},
  {cz:"kůň",uz:"ot",ru:"лошадь",cat:"hayvonlar",ex:"Bílý kůň. — Oq ot."},
  {cz:"kráva",uz:"sigir",ru:"корова",cat:"hayvonlar",ex:"Kráva dává mléko. — Sigir sut beradi."},
  {cz:"ovce",uz:"qo'y",ru:"овца",cat:"hayvonlar",ex:"Bílá ovce. — Oq qo'y."},
  {cz:"prase",uz:"cho'chqa",ru:"свинья",cat:"hayvonlar",ex:"Divoké prase. — Yovvoyi cho'chqa."},
  {cz:"slepice",uz:"tovuq",ru:"курица",cat:"hayvonlar",ex:"Domácí slepice. — Uy tovug'i."},
  {cz:"ryba",uz:"baliq",ru:"рыба",cat:"hayvonlar",ex:"Zlatá rybka. — Oltin baliq."},
  {cz:"pták",uz:"qush",ru:"птица",cat:"hayvonlar",ex:"Zpívající pták. — Sayraydigan qush."},
  {cz:"lev",uz:"sher",ru:"лев",cat:"hayvonlar",ex:"Africký lev. — Afrika sheri."},
  {cz:"tygr",uz:"yo'lbars",ru:"тигр",cat:"hayvonlar",ex:"Sibiřský tygr. — Sibir yo'lbarsi."},
  {cz:"medvěd",uz:"ayiq",ru:"медведь",cat:"hayvonlar",ex:"Hnědý medvěd. — Jigarrang ayiq."},
  {cz:"slon",uz:"fil",ru:"слон",cat:"hayvonlar",ex:"Africký slon. — Afrika fili."},
  {cz:"opice",uz:"maymun",ru:"обезьяна",cat:"hayvonlar",ex:"Veselá opice. — Quvnoq maymun."},
  {cz:"had",uz:"ilon",ru:"змея",cat:"hayvonlar",ex:"Jedovatý had. — Zaharli ilon."},

  {cz:"slunce",uz:"quyosh",ru:"солнце",cat:"tabiat",ex:"Jasné slunce. — Yorqin quyosh."},
  {cz:"měsíc",uz:"oy",ru:"луна",cat:"tabiat",ex:"Úplněk. — To'lin oy."},
  {cz:"hvězda",uz:"yulduz",ru:"звезда",cat:"tabiat",ex:"Padající hvězda. — Tushayotgan yulduz."},
  {cz:"nebe",uz:"osmon",ru:"небо",cat:"tabiat",ex:"Modré nebe. — Ko'k osmon."},
  {cz:"oblak",uz:"bulut",ru:"облако",cat:"tabiat",ex:"Bílý oblak. — Oq bulut."},
  {cz:"déšť",uz:"yomg'ir",ru:"дождь",cat:"tabiat",ex:"Silný déšť. — Kuchli yomg'ir."},
  {cz:"sníh",uz:"qor",ru:"снег",cat:"tabiat",ex:"Čerstvý sníh. — Yangi qor."},
  {cz:"vítr",uz:"shamol",ru:"ветер",cat:"tabiat",ex:"Silný vítr. — Kuchli shamol."},
  {cz:"řeka",uz:"daryo",ru:"река",cat:"tabiat",ex:"Rychlá řeka. — Tez oqar daryo."},
  {cz:"moře",uz:"dengiz",ru:"море",cat:"tabiat",ex:"Teplé moře. — Iliq dengiz."},
  {cz:"hora",uz:"tog'",ru:"гора",cat:"tabiat",ex:"Vysoká hora. — Baland tog'."},
  {cz:"les",uz:"o'rmon",ru:"лес",cat:"tabiat",ex:"Hustý les. — Qalin o'rmon."},
  {cz:"louka",uz:"o'tloq",ru:"луг",cat:"tabiat",ex:"Zelená louka. — Yashil o'tloq."},
  {cz:"pole",uz:"dala",ru:"поле",cat:"tabiat",ex:"Pšeničné pole. — Bug'doy dalasi."},
  {cz:"kámen",uz:"tosh",ru:"камень",cat:"tabiat",ex:"Hladký kámen. — Silliq tosh."},
  {cz:"písek",uz:"qum",ru:"песок",cat:"tabiat",ex:"Zlatý písek. — Oltin qum."},
  {cz:"tráva",uz:"o't",ru:"трава",cat:"tabiat",ex:"Zelená tráva. — Yashil o't."},
  {cz:"květ",uz:"gul",ru:"цветок",cat:"tabiat",ex:"Krásný květ. — Chiroyli gul."},
  {cz:"strom",uz:"daraxt",ru:"дерево",cat:"tabiat",ex:"Vysoký strom. — Baland daraxt."},
  {cz:"země",uz:"yer/zamin",ru:"земля",cat:"tabiat",ex:"Planeta Země. — Yer sayyorasi."},

  {cz:"dům",uz:"uy",ru:"дом",cat:"uy",ex:"Velký dům. — Katta uy."},
  {cz:"byt",uz:"kvartira",ru:"квартира",cat:"uy",ex:"Malý byt. — Kichkina kvartira."},
  {cz:"pokoj",uz:"xona",ru:"комната",cat:"uy",ex:"Světlý pokoj. — Yorug' xona."},
  {cz:"kuchyně",uz:"oshxona",ru:"кухня",cat:"uy",ex:"Moderní kuchyně. — Zamonaviy oshxona."},
  {cz:"koupelna",uz:"hammom",ru:"ванная",cat:"uy",ex:"Velká koupelna. — Katta hammom."},
  {cz:"obývací pokoj",uz:"mehmonxona",ru:"гостиная",cat:"uy",ex:"Prostorný obývací pokoj. — Keng mehmonxona."},
  {cz:"ložnice",uz:"yotoqxona",ru:"спальня",cat:"uy",ex:"Tichá ložnice. — Sokin yotoqxona."},
  {cz:"dvere",uz:"eshik",ru:"дверь",cat:"uy",ex:"Zavřete dvere. — Eshikni yoping."},
  {cz:"okno",uz:"deraza",ru:"окно",cat:"uy",ex:"Otevřete okno. — Derazani oching."},
  {cz:"stůl",uz:"stol",ru:"стол",cat:"uy",ex:"Dřevěný stůl. — Yog'och stol."},
  {cz:"židle",uz:"stul",ru:"стул",cat:"uy",ex:"Pohodlná židle. — Qulay stul."},
  {cz:"postel",uz:"karavot",ru:"кровать",cat:"uy",ex:"Měkká postel. — Yumshoq karavot."},
  {cz:"skříň",uz:"shkaf",ru:"шкаф",cat:"uy",ex:"Velká skříň. — Katta shkaf."},
  {cz:"lampa",uz:"chiroq",ru:"лампа",cat:"uy",ex:"Stolní lampa. — Stol chiroq'i."},
  {cz:"televize",uz:"televizor",ru:"телевизор",cat:"uy",ex:"Nová televize. — Yangi televizor."},
  {cz:"telefon",uz:"telefon",ru:"телефон",cat:"uy",ex:"Mobilní telefon. — Mobil telefon."},
  {cz:"lednice",uz:"muzlatgich",ru:"холодильник",cat:"uy",ex:"Plná lednice. — To'la muzlatgich."},
  {cz:"sporák",uz:"plita",ru:"плита",cat:"uy",ex:"Plynový sporák. — Gaz plitasi."},
  {cz:"dřez",uz:"lavabo",ru:"раковина",cat:"uy",ex:"Kuchyňský dřez. — Oshxona lavabosi."},
  {cz:"podlaha",uz:"pol",ru:"пол",cat:"uy",ex:"Dřevěná podlaha. — Yog'och pol."},

  {cz:"košile",uz:"ko'ylak",ru:"рубашка",cat:"kiyim",ex:"Bílá košile. — Oq ko'ylak."},
  {cz:"kalhoty",uz:"shimlar",ru:"брюки",cat:"kiyim",ex:"Černé kalhoty. — Qora shimlar."},
  {cz:"sukně",uz:"yubka",ru:"юбка",cat:"kiyim",ex:"Krátká sukně. — Qisqa yubka."},
  {cz:"šaty",uz:"ko'ylak (ayol)",ru:"платье",cat:"kiyim",ex:"Letní šaty. — Yozgi ko'ylak."},
  {cz:"boty",uz:"poyabzal",ru:"туфли",cat:"kiyim",ex:"Kožené boty. — Charm poyabzal."},
  {cz:"ponožky",uz:"paypoq",ru:"носки",cat:"kiyim",ex:"Teplé ponožky. — Issiq paypoq."},
  {cz:"svetr",uz:"sviter",ru:"свитер",cat:"kiyim",ex:"Vlněný svetr. — Jun sviter."},
  {cz:"kabát",uz:"palto",ru:"пальто",cat:"kiyim",ex:"Zimní kabát. — Qishki palto."},
  {cz:"čepice",uz:"qalpoq",ru:"шапка",cat:"kiyim",ex:"Teplá čepice. — Issiq qalpoq."},
  {cz:"šátek",uz:"ro'mol",ru:"платок",cat:"kiyim",ex:"Hedvábný šátek. — Ipak ro'mol."},
  {cz:"rukavice",uz:"qo'lqop",ru:"перчатки",cat:"kiyim",ex:"Zimní rukavice. — Qishki qo'lqop."},
  {cz:"kravata",uz:"galstuk",ru:"галстук",cat:"kiyim",ex:"Hedvábná kravata. — Ipak galstuk."},
  {cz:"brýle",uz:"ko'zoynak",ru:"очки",cat:"kiyim",ex:"Sluneční brýle. — Quyosh ko'zoynagi."},
  {cz:"kabelka",uz:"çanta",ru:"сумка",cat:"kiyim",ex:"Kožená kabelka. — Charm çanta."},
  {cz:"prsten",uz:"uzuk",ru:"кольцо",cat:"kiyim",ex:"Zlatý prsten. — Oltin uzuk."},

  {cz:"fotbal",uz:"futbol",ru:"футбол",cat:"sport",ex:"Hrát fotbal. — Futbol o'ynash."},
  {cz:"tenis",uz:"tennis",ru:"теннис",cat:"sport",ex:"Hrát tenis. — Tennis o'ynash."},
  {cz:"plavání",uz:"suzish",ru:"плавание",cat:"sport",ex:"Jít plavat. — Suzishga borish."},
  {cz:"běhání",uz:"yugurish",ru:"бег",cat:"sport",ex:"Ranní běhání. — Ertalabki yugurish."},
  {cz:"cyklistika",uz:"velosiped",ru:"велосипед",cat:"sport",ex:"Horská cyklistika. — Tog' velosipedi."},
  {cz:"hokej",uz:"xokkey",ru:"хоккей",cat:"sport",ex:"Lední hokej. — Muz xokkeyi."},
  {cz:"basketbal",uz:"basketbol",ru:"баскетбол",cat:"sport",ex:"Hrát basketbal. — Basketbol o'ynash."},
  {cz:"volejbal",uz:"voleybol",ru:"волейбол",cat:"sport",ex:"Plážový volejbal. — Plyaj voleyboli."},
  {cz:"lyžování",uz:"chang'i uchish",ru:"лыжи",cat:"sport",ex:"Alpské lyžování. — Tog' chang'isi."},
  {cz:"gym",uz:"sport zali",ru:"тренажёрный зал",cat:"sport",ex:"Chodím do gymu. — Sport zaliga boraman."},

  {cz:"auto",uz:"mashina",ru:"машина",cat:"transport",ex:"Nové auto. — Yangi mashina."},
  {cz:"autobus",uz:"avtobus",ru:"автобус",cat:"transport",ex:"Městský autobus. — Shahar avtobusi."},
  {cz:"vlak",uz:"poyezd",ru:"поезд",cat:"transport",ex:"Rychlý vlak. — Tez poyezd."},
  {cz:"letadlo",uz:"samolyot",ru:"самолёт",cat:"transport",ex:"Velké letadlo. — Katta samolyot."},
  {cz:"metro",uz:"metro",ru:"метро",cat:"transport",ex:"Pražské metro. — Praga metrosi."},
  {cz:"tramvaj",uz:"tramvay",ru:"трамвай",cat:"transport",ex:"Historická tramvaj. — Tarixiy tramvay."},
  {cz:"taxík",uz:"taksi",ru:"такси",cat:"transport",ex:"Zavolat taxík. — Taksi chaqirish."},
  {cz:"kolo",uz:"velosiped",ru:"велосипед",cat:"transport",ex:"Horské kolo. — Tog' velosipedi."},
  {cz:"loď",uz:"kema",ru:"корабль",cat:"transport",ex:"Velká loď. — Katta kema."},
  {cz:"letiště",uz:"aeroport",ru:"аэропорт",cat:"transport",ex:"Mezinárodní letiště. — Xalqaro aeroport."},
  {cz:"stanice",uz:"bekat",ru:"станция",cat:"transport",ex:"Vlakové nádraží. — Temir yo'l bekati."},
  {cz:"zastávka",uz:"to'xtash joyi",ru:"остановка",cat:"transport",ex:"Autobusová zastávka. — Avtobus to'xtash joyi."},
  {cz:"jízdní řád",uz:"jadval",ru:"расписание",cat:"transport",ex:"Jízdní řád vlaku. — Poyezd jadvali."},
  {cz:"lístek",uz:"chipta",ru:"билет",cat:"transport",ex:"Kupte si lístek. — Chipta sotib oling."},
  {cz:"řidič",uz:"haydovchi",ru:"водитель",cat:"transport",ex:"Dobrý řidič. — Yaxshi haydovchi."},

  {cz:"škola",uz:"maktab",ru:"школа",cat:"maktab",ex:"Základní škola. — Boshlang'ich maktab."},
  {cz:"učitel",uz:"o'qituvchi",ru:"учитель",cat:"maktab",ex:"Dobrý učitel. — Yaxshi o'qituvchi."},
  {cz:"žák",uz:"o'quvchi",ru:"ученик",cat:"maktab",ex:"Pilný žák. — Mehnatkash o'quvchi."},
  {cz:"kniha",uz:"kitob",ru:"книга",cat:"maktab",ex:"Zajímavá kniha. — Qiziqarli kitob."},
  {cz:"sešit",uz:"daftar",ru:"тетрадь",cat:"maktab",ex:"Nový sešit. — Yangi daftar."},
  {cz:"pero",uz:"qalam",ru:"ручка",cat:"maktab",ex:"Modré pero. — Ko'k qalam."},
  {cz:"tužka",uz:"qo'rg'oshin qalam",ru:"карандаш",cat:"maktab",ex:"Naostřená tužka. — O'tkirlangan qalam."},
  {cz:"tabule",uz:"doska",ru:"доска",cat:"maktab",ex:"Bílá tabule. — Oq doska."},
  {cz:"třída",uz:"sinf",ru:"класс",cat:"maktab",ex:"Třída je velká. — Sinf katta."},
  {cz:"matematika",uz:"matematika",ru:"математика",cat:"maktab",ex:"Těžká matematika. — Qiyin matematika."},
  {cz:"čeština",uz:"chex tili",ru:"чешский язык",cat:"maktab",ex:"Učím se češtinu. — Chex tilini o'rganaman."},
  {cz:"angličtina",uz:"ingliz tili",ru:"английский",cat:"maktab",ex:"Mluvíš anglicky? — Inglizcha gaplashasizmi?"},
  {cz:"dějepis",uz:"tarix",ru:"история",cat:"maktab",ex:"Zajímavý dějepis. — Qiziqarli tarix."},
  {cz:"zeměpis",uz:"geografiya",ru:"география",cat:"maktab",ex:"Mapu zeměpisu. — Geografiya xaritasi."},
  {cz:"domácí úkol",uz:"uy ishi",ru:"домашнее задание",cat:"maktab",ex:"Udělat domácí úkol. — Uy ishini qilish."},
  {cz:"zkoušení",uz:"imtihon",ru:"экзамен",cat:"maktab",ex:"Těžké zkoušení. — Qiyin imtihon."},
  {cz:"přestávka",uz:"tanaffus",ru:"перемена",cat:"maktab",ex:"Krátká přestávka. — Qisqa tanaffus."},
  {cz:"ředitel",uz:"direktor",ru:"директор",cat:"maktab",ex:"Přísný ředitel. — Qattiq direktor."},
  {cz:"výuka",uz:"dars",ru:"урок",cat:"maktab",ex:"Zajímavá výuka. — Qiziqarli dars."},
  {cz:"univezita",uz:"universitet",ru:"университет",cat:"maktab",ex:"Pražská univerzita. — Praga universiteti."},

  {cz:"práce",uz:"ish",ru:"работа",cat:"ish",ex:"Nová práce. — Yangi ish."},
  {cz:"kancelář",uz:"ofis",ru:"офис",cat:"ish",ex:"Moderní kancelář. — Zamonaviy ofis."},
  {cz:"šéf",uz:"boss/xo'jayin",ru:"начальник",cat:"ish",ex:"Nový šéf. — Yangi boss."},
  {cz:"zaměstnanec",uz:"xodim",ru:"сотрудник",cat:"ish",ex:"Dobrý zaměstnanec. — Yaxshi xodim."},
  {cz:"plat",uz:"maosh",ru:"зарплата",cat:"ish",ex:"Vysoký plat. — Yuqori maosh."},
  {cz:"schůze",uz:"yig'ilish",ru:"совещание",cat:"ish",ex:"Důležitá schůze. — Muhim yig'ilish."},
  {cz:"počítač",uz:"kompyuter",ru:"компьютер",cat:"ish",ex:"Nový počítač. — Yangi kompyuter."},
  {cz:"email",uz:"elektron pochta",ru:"электронная почта",cat:"ish",ex:"Psát email. — Email yozish."},
  {cz:"projekt",uz:"loyiha",ru:"проект",cat:"ish",ex:"Nový projekt. — Yangi loyiha."},
  {cz:"smlouva",uz:"shartnoma",ru:"договор",cat:"ish",ex:"Podepsat smlouvu. — Shartnoma imzolash."},
  {cz:"dovolená",uz:"ta'til",ru:"отпуск",cat:"ish",ex:"Letní dovolená. — Yozgi ta'til."},
  {cz:"nemocenská",uz:"kasallik ta'tili",ru:"больничный",cat:"ish",ex:"Být na nemocenské. — Kasallik ta'tilida bo'lish."},
  {cz:"lékař",uz:"shifokor",ru:"врач",cat:"ish",ex:"Rodinný lékař. — Oilaviy shifokor."},
  {cz:"inženýr",uz:"muhandis",ru:"инженер",cat:"ish",ex:"Stavební inženýr. — Qurilish muhandisi."},
  {cz:"právník",uz:"huquqshunos",ru:"юрист",cat:"ish",ex:"Dobrý právník. — Yaxshi huquqshunos."},

  {cz:"dnes",uz:"bugun",ru:"сегодня",cat:"vaqt",ex:"Dnes je pondělí. — Bugun dushanba."},
  {cz:"včera",uz:"kecha",ru:"вчера",cat:"vaqt",ex:"Včera pršelo. — Kecha yomg'ir yog'di."},
  {cz:"zítra",uz:"ertaga",ru:"завтра",cat:"vaqt",ex:"Zítra přijdu. — Ertaga kelaman."},
  {cz:"ráno",uz:"ertalab",ru:"утро",cat:"vaqt",ex:"Ráno vstávám brzy. — Ertalab erta turaman."},
  {cz:"odpoledne",uz:"tushdan keyin",ru:"после обеда",cat:"vaqt",ex:"Odpoledne pracuji. — Tushdan keyin ishlayman."},
  {cz:"večer",uz:"kech",ru:"вечер",cat:"vaqt",ex:"Každý večer čtu. — Har kech o'qiyman."},
  {cz:"noc",uz:"tun",ru:"ночь",cat:"vaqt",ex:"Tmavá noc. — Qorong'u tun."},
  {cz:"týden",uz:"hafta",ru:"неделя",cat:"vaqt",ex:"Tento týden. — Bu hafta."},
  {cz:"měsíc",uz:"oy",ru:"месяц",cat:"vaqt",ex:"Minulý měsíc. — O'tgan oy."},
  {cz:"rok",uz:"yil",ru:"год",cat:"vaqt",ex:"Nový rok. — Yangi yil."},
  {cz:"pondělí",uz:"dushanba",ru:"понедельник",cat:"vaqt",ex:"V pondělí pracuji. — Dushanbada ishlayman."},
  {cz:"úterý",uz:"seshanba",ru:"вторник",cat:"vaqt",ex:"V úterý mám schůzi. — Seshanbada yig'ilishim bor."},
  {cz:"středa",uz:"chorshanba",ru:"среда",cat:"vaqt",ex:"Ve středu hraji tenis. — Chorshanbada tennis o'ynayman."},
  {cz:"čtvrtek",uz:"payshanba",ru:"четверг",cat:"vaqt",ex:"Ve čtvrtek — Payshanbada."},
  {cz:"pátek",uz:"juma",ru:"пятница",cat:"vaqt",ex:"V pátek — Jumada."},
  {cz:"sobota",uz:"shanba",ru:"суббота",cat:"vaqt",ex:"V sobotu — Shanbada."},
  {cz:"neděle",uz:"yakshanba",ru:"воскресенье",cat:"vaqt",ex:"V neděli — Yakshanbada."},
  {cz:"hodina",uz:"soat",ru:"час",cat:"vaqt",ex:"Jedna hodina. — Bir soat."},
  {cz:"minuta",uz:"daqiqa",ru:"минута",cat:"vaqt",ex:"Pět minut. — Besh daqiqa."},
  {cz:"sekunda",uz:"soniya",ru:"секунда",cat:"vaqt",ex:"Jedna sekunda. — Bir soniya."},

  {cz:"jet",uz:"bormoq",ru:"ехать",cat:"fe'llar",ex:"Jdu do školy. — Maktabga boraman."},
  {cz:"přijít",uz:"kelmoq",ru:"прийти",cat:"fe'llar",ex:"Přijdu zítra. — Ertaga kelaman."},
  {cz:"mluvit",uz:"gapirmoq",ru:"говорить",cat:"fe'llar",ex:"Mluvím česky. — Chex tilida gapiraman."},
  {cz:"psát",uz:"yozmoq",ru:"писать",cat:"fe'llar",ex:"Píšu dopis. — Xat yozaman."},
  {cz:"číst",uz:"o'qimoq",ru:"читать",cat:"fe'llar",ex:"Čtu knihu. — Kitob o'qiyman."},
  {cz:"jíst",uz:"yemoq",ru:"есть",cat:"fe'llar",ex:"Jím polévku. — Sho'rva yeyapman."},
  {cz:"pít",uz:"ichmoq",ru:"пить",cat:"fe'llar",ex:"Piješ kávu? — Qahva ichasizmi?"},
  {cz:"spát",uz:"uxlamoq",ru:"спать",cat:"fe'llar",ex:"Spím osm hodin. — Sakkiz soat uxlayman."},
  {cz:"pracovat",uz:"ishlamoq",ru:"работать",cat:"fe'llar",ex:"Pracuji v kanceláři. — Ofisda ishlayman."},
  {cz:"studovat",uz:"o'qimoq (tahsil)",ru:"учиться",cat:"fe'llar",ex:"Studuji češtinu. — Chex tilini o'qiyman."},
  {cz:"koupit",uz:"sotib olmoq",ru:"купить",cat:"fe'llar",ex:"Koupit chléb. — Non sotib olish."},
  {cz:"prodat",uz:"sotmoq",ru:"продать",cat:"fe'llar",ex:"Prodat auto. — Mashina sotish."},
  {cz:"pomoct",uz:"yordam bermoq",ru:"помочь",cat:"fe'llar",ex:"Pomůžeš mi? — Menga yordam berasizmi?"},
  {cz:"vidět",uz:"ko'rmoq",ru:"видеть",cat:"fe'llar",ex:"Vidím horu. — Tog'ni ko'raman."},
  {cz:"slyšet",uz:"eshitmoq",ru:"слышать",cat:"fe'llar",ex:"Slyším hudbu. — Musiqa eshitaman."},
  {cz:"znát",uz:"bilmoq",ru:"знать",cat:"fe'llar",ex:"Znám Prahu. — Pragani bilaman."},
  {cz:"chtít",uz:"xohlamoq",ru:"хотеть",cat:"fe'llar",ex:"Chci kávu. — Qahva xohlayman."},
  {cz:"muset",uz:"kerak",ru:"должен",cat:"fe'llar",ex:"Musím jít. — Borishim kerak."},
  {cz:"moci",uz:"mumoq/qila olmoq",ru:"мочь",cat:"fe'llar",ex:"Mohu pomoci. — Yordam bera olaman."},
  {cz:"hrát",uz:"o'ynamoq",ru:"играть",cat:"fe'llar",ex:"Hraju fotbal. — Futbol o'ynayman."},
  {cz:"zpívat",uz:"qo'shiq aytmoq",ru:"петь",cat:"fe'llar",ex:"Ráda zpívám. — Qo'shiq aytishni yaxshi ko'raman."},
  {cz:"tančit",uz:"raqs tushmoq",ru:"танцевать",cat:"fe'llar",ex:"Umíš tančit? — Raqs tusha olasizmi?"},
  {cz:"vařit",uz:"pishirmoq",ru:"готовить",cat:"fe'llar",ex:"Vařím večeři. — Kechki ovqat pishiraman."},
  {cz:"cestovat",uz:"sayohat qilmoq",ru:"путешествовать",cat:"fe'llar",ex:"Rád cestuji. — Sayohat qilishni yaxshi ko'raman."},
  {cz:"otevřít",uz:"ochmoq",ru:"открыть",cat:"fe'llar",ex:"Otevřete okno! — Derazani oching!"},
  {cz:"zavřít",uz:"yopmoq",ru:"закрыть",cat:"fe'llar",ex:"Zavřete dveře! — Eshikni yoping!"},
  {cz:"začít",uz:"boshlmoq",ru:"начать",cat:"fe'llar",ex:"Začneme pracovat. — Ishlashni boshlaymiz."},
  {cz:"skončit",uz:"tugatmoq",ru:"закончить",cat:"fe'llar",ex:"Skončím v pět. — Beshda tugataman."},
  {cz:"čekat",uz:"kutmoq",ru:"ждать",cat:"fe'llar",ex:"Čekám na autobus. — Avtobusni kutaman."},
  {cz:"hledat",uz:"qidirmoq",ru:"искать",cat:"fe'llar",ex:"Hledám práci. — Ish qidiraman."},

  {cz:"velký",uz:"katta",ru:"большой",cat:"sifatlar",ex:"Velký dům. — Katta uy."},
  {cz:"malý",uz:"kichkina",ru:"маленький",cat:"sifatlar",ex:"Malý pes. — Kichkina it."},
  {cz:"dobrý",uz:"yaxshi",ru:"хороший",cat:"sifatlar",ex:"Dobrý člověk. — Yaxshi odam."},
  {cz:"špatný",uz:"yomon",ru:"плохой",cat:"sifatlar",ex:"Špatný den. — Yomon kun."},
  {cz:"krásný",uz:"chiroyli",ru:"красивый",cat:"sifatlar",ex:"Krásné město. — Chiroyli shahar."},
  {cz:"ošklivý",uz:"xunuk",ru:"некрасивый",cat:"sifatlar",ex:"Ošklivé počasí. — Xunuk ob-havo."},
  {cz:"rychlý",uz:"tez",ru:"быстрый",cat:"sifatlar",ex:"Rychlé auto. — Tez mashina."},
  {cz:"pomalý",uz:"sekin",ru:"медленный",cat:"sifatlar",ex:"Pomalý vlak. — Sekin poyezd."},
  {cz:"starý",uz:"keksa/eski",ru:"старый",cat:"sifatlar",ex:"Starý dům. — Eski uy."},
  {cz:"nový",uz:"yangi",ru:"новый",cat:"sifatlar",ex:"Nový telefon. — Yangi telefon."},
  {cz:"mladý",uz:"yosh",ru:"молодой",cat:"sifatlar",ex:"Mladý muž. — Yosh yigit."},
  {cz:"teplý",uz:"iliq",ru:"тёплый",cat:"sifatlar",ex:"Teplý čaj. — Iliq choy."},
  {cz:"studený",uz:"sovuq",ru:"холодный",cat:"sifatlar",ex:"Studená voda. — Sovuq suv."},
  {cz:"horký",uz:"issiq",ru:"горячий",cat:"sifatlar",ex:"Horká polévka. — Issiq sho'rva."},
  {cz:"sladký",uz:"shirin",ru:"сладкий",cat:"sifatlar",ex:"Sladký čaj. — Shirin choy."},
  {cz:"kyselý",uz:"nordon",ru:"кислый",cat:"sifatlar",ex:"Kyselé jablko. — Nordon olma."},
  {cz:"tvrdý",uz:"qattiq",ru:"твёрдый",cat:"sifatlar",ex:"Tvrdý chléb. — Qattiq non."},
  {cz:"měkký",uz:"yumshoq",ru:"мягкий",cat:"sifatlar",ex:"Měkký polštář. — Yumshoq yostiq."},
  {cz:"těžký",uz:"og'ir/qiyin",ru:"тяжёлый/трудный",cat:"sifatlar",ex:"Těžká práce. — Og'ir ish."},
  {cz:"lehký",uz:"yengil/oson",ru:"лёгкий/простой",cat:"sifatlar",ex:"Lehká úloha. — Oson vazifa."},
  {cz:"draho",uz:"qimmat",ru:"дорого",cat:"sifatlar",ex:"Je to draho. — Bu qimmat."},
  {cz:"levný",uz:"arzon",ru:"дешёвый",cat:"sifatlar",ex:"Levný lístek. — Arzon chipta."},
  {cz:"čistý",uz:"toza",ru:"чистый",cat:"sifatlar",ex:"Čistý pokoj. — Toza xona."},
  {cz:"špinavý",uz:"iflos",ru:"грязный",cat:"sifatlar",ex:"Špinavé auto. — Iflos mashina."},
  {cz:"tichý",uz:"sokin",ru:"тихий",cat:"sifatlar",ex:"Tichá ulice. — Sokin ko'cha."},

  {cz:"Praha",uz:"Praga",ru:"Прага",cat:"shahar",ex:"Praha je krásné město. — Praga chiroyli shahar."},
  {cz:"město",uz:"shahar",ru:"город",cat:"shahar",ex:"Velké město. — Katta shahar."},
  {cz:"vesnice",uz:"qishloq",ru:"деревня",cat:"shahar",ex:"Malá vesnice. — Kichkina qishloq."},
  {cz:"ulice",uz:"ko'cha",ru:"улица",cat:"shahar",ex:"Hlavní ulice. — Asosiy ko'cha."},
  {cz:"náměstí",uz:"maydon",ru:"площадь",cat:"shahar",ex:"Staroměstské náměstí. — Eski shahar maydoni."},
  {cz:"park",uz:"bog'",ru:"парк",cat:"shahar",ex:"Mestský park. — Shahar bog'i."},
  {cz:"most",uz:"ko'prik",ru:"мост",cat:"shahar",ex:"Karlův most. — Karl ko'prigi."},
  {cz:"nemocnice",uz:"kasalxona",ru:"больница",cat:"shahar",ex:"Velká nemocnice. — Katta kasalxona."},
  {cz:"lékárna",uz:"dorixona",ru:"аптека",cat:"shahar",ex:"Noční lékárna. — Tunda dorixona."},
  {cz:"obchod",uz:"do'kon",ru:"магазин",cat:"shahar",ex:"Potravinový obchod. — Oziq-ovqat do'koni."},
  {cz:"restaurace",uz:"restoran",ru:"ресторан",cat:"shahar",ex:"Česká restaurace. — Chex restorani."},
  {cz:"kavárna",uz:"qahvaxona",ru:"кафе",cat:"shahar",ex:"Útulná kavárna. — Qulay qahvaxona."},
  {cz:"hotel",uz:"mehmonxona",ru:"гостиница",cat:"shahar",ex:"Luxusní hotel. — Hashamatli mehmonxona."},
  {cz:"banka",uz:"bank",ru:"банк",cat:"shahar",ex:"Centrální banka. — Markaziy bank."},
  {cz:"pošta",uz:"pochta",ru:"почта",cat:"shahar",ex:"Česká pošta. — Chex pochtasi."},
  {cz:"muzeum",uz:"muzey",ru:"музей",cat:"shahar",ex:"Národní muzeum. — Milliy muzey."},
  {cz:"divadlo",uz:"teatr",ru:"театр",cat:"shahar",ex:"Národní divadlo. — Milliy teatr."},
  {cz:"kino",uz:"kino",ru:"кино",cat:"shahar",ex:"Nové kino. — Yangi kino."},
  {cz:"kostel",uz:"cherkov",ru:"церковь",cat:"shahar",ex:"Starý kostel. — Eski cherkov."},
  {cz:"hrad",uz:"qal'a",ru:"замок",cat:"shahar",ex:"Pražský hrad. — Praga qal'asi."},

  {cz:"zdraví",uz:"sog'liq",ru:"здоровье",cat:"sog'liq",ex:"Dobré zdraví. — Yaxshi sog'liq."},
  {cz:"nemocný",uz:"kasal",ru:"больной",cat:"sog'liq",ex:"Jsem nemocný. — Men kasalman."},
  {cz:"zdravý",uz:"sog'lom",ru:"здоровый",cat:"sog'liq",ex:"Zdravý životní styl. — Sog'lom turmush tarzi."},
  {cz:"bolí mě",uz:"og'riyapti",ru:"болит",cat:"sog'liq",ex:"Bolí mě hlava. — Boshim og'riyapti."},
  {cz:"teplota",uz:"harorat",ru:"температура",cat:"sog'liq",ex:"Mám teplotu. — Haroratim bor."},
  {cz:"kašel",uz:"yo'tal",ru:"кашель",cat:"sog'liq",ex:"Silný kašel. — Kuchli yo'tal."},
  {cz:"rýma",uz:"tumov",ru:"насморк",cat:"sog'liq",ex:"Mám rýmu. — Tumovim bor."},
  {cz:"lék",uz:"dori",ru:"лекарство",cat:"sog'liq",ex:"Vzít lék. — Dori ichish."},
  {cz:"recept",uz:"retsept",ru:"рецепт",cat:"sog'liq",ex:"Lékařský recept. — Shifokor retsepti."},
  {cz:"operace",uz:"operatsiya",ru:"операция",cat:"sog'liq",ex:"Malá operace. — Kichik operatsiya."},
  {cz:"pojištění",uz:"sug'urta",ru:"страховка",cat:"sog'liq",ex:"Zdravotní pojištění. — Tibbiy sug'urta."},

  {cz:"pas",uz:"pasport",ru:"паспорт",cat:"sayohat",ex:"Platný pas. — Amal qiluvchi pasport."},
  {cz:"víza",uz:"viza",ru:"виза",cat:"sayohat",ex:"Schengenská víza. — Shengen vizasi."},
  {cz:"zavazadlo",uz:"bagaj",ru:"багаж",cat:"sayohat",ex:"Těžké zavazadlo. — Og'ir bagaj."},
  {cz:"hotel",uz:"mehmonxona",ru:"отель",cat:"sayohat",ex:"Zarezervovat hotel. — Mehmonxona band qilish."},
  {cz:"mapa",uz:"xarita",ru:"карта",cat:"sayohat",ex:"Turistická mapa. — Sayyohlik xaritasi."},
  {cz:"průvodce",uz:"gid",ru:"гид",cat:"sayohat",ex:"Dobrý průvodce. — Yaxshi gid."},
  {cz:"výlet",uz:"sayr",ru:"экскурсия",cat:"sayohat",ex:"Jednodenní výlet. — Bir kunlik sayr."},
  {cz:"turistika",uz:"turizm",ru:"туризм",cat:"sayohat",ex:"Horská turistika. — Tog' turizma."},
  {cz:"ubytování",uz:"yashash joyi",ru:"жильё",cat:"sayohat",ex:"Lacné ubytování. — Arzon yashash joyi."},
  {cz:"rezervace",uz:"band qilish",ru:"бронирование",cat:"sayohat",ex:"Online rezervace. — Onlayn band qilish."},

  {cz:"peníze",uz:"pul",ru:"деньги",cat:"boshqa",ex:"Nemám peníze. — Pulim yo'q."},
  {cz:"cena",uz:"narx",ru:"цена",cat:"boshqa",ex:"Vysoká cena. — Yuqori narx."},
  {cz:"koruna",uz:"krona",ru:"крона",cat:"boshqa",ex:"Česká koruna. — Chex kronasi."},
  {cz:"euro",uz:"yevro",ru:"евро",cat:"boshqa",ex:"Mám euro. — Menda yevro bor."},
  {cz:"internet",uz:"internet",ru:"интернет",cat:"boshqa",ex:"Rychlý internet. — Tez internet."},
  {cz:"počasí",uz:"ob-havo",ru:"погода",cat:"boshqa",ex:"Jaké je počasí? — Ob-havo qanday?"},
  {cz:"jaro",uz:"bahor",ru:"весна",cat:"boshqa",ex:"Krásné jaro. — Chiroyli bahor."},
  {cz:"léto",uz:"yoz",ru:"лето",cat:"boshqa",ex:"Teplé léto. — Issiq yoz."},
  {cz:"podzim",uz:"kuz",ru:"осень",cat:"boshqa",ex:"Zlatý podzim. — Oltin kuz."},
  {cz:"zima",uz:"qish",ru:"зима",cat:"boshqa",ex:"Chladná zima. — Sovuq qish."},
  {cz:"barva",uz:"rang",ru:"цвет",cat:"boshqa",ex:"Jaká barva? — Qanday rang?"},
  {cz:"číslo",uz:"son/raqam",ru:"число/номер",cat:"boshqa",ex:"Vaše číslo? — Sizning raqamingiz?"},
  {cz:"jméno",uz:"ism",ru:"имя",cat:"boshqa",ex:"Vaše jméno? — Sizning ismingiz?"},
  {cz:"adresa",uz:"manzil",ru:"адрес",cat:"boshqa",ex:"Vaše adresa? — Sizning manzilingiz?"},
  {cz:"slovo",uz:"so'z",ru:"слово",cat:"boshqa",ex:"Nové slovo. — Yangi so'z."},
  {cz:"věta",uz:"gap",ru:"предложение",cat:"boshqa",ex:"Krátká věta. — Qisqa gap."},
  {cz:"jazyk",uz:"til",ru:"язык",cat:"boshqa",ex:"Cizí jazyk. — Chet tili."},
  {cz:"otázka",uz:"savol",ru:"вопрос",cat:"boshqa",ex:"Dobrá otázka. — Yaxshi savol."},
  {cz:"odpověď",uz:"javob",ru:"ответ",cat:"boshqa",ex:"Správná odpověď. — To'g'ri javob."},
  {cz:"problém",uz:"muammo",ru:"проблема",cat:"boshqa",ex:"Velký problém. — Katta muammo."},
];

const catNames = {
  all:"Barcha",
  salomlashuv:"Salomlashuv",
  raqamlar:"Raqamlar",
  ranglar:"Ranglar",
  oila:"Oila",
  ovqat:"Ovqat",
  hayvonlar:"Hayvonlar",
  tabiat:"Tabiat",
  uy:"Uy",
  kiyim:"Kiyim",
  sport:"Sport",
  transport:"Transport",
  maktab:"Maktab",
  ish:"Ish",
  vaqt:"Vaqt",
  "fe'llar":"Fe'llar",
  sifatlar:"Sifatlar",
  shahar:"Shahar",
  "sog'liq":"Sog'liq",
  sayohat:"Sayohat",
  boshqa:"Boshqa"
};

let status = {};
let currentCat = 'all';
let currentMode = 'grid';
let expandedIdx = -1;

try { const s = localStorage.getItem('cz_status'); if(s) status = JSON.parse(s); } catch(e){}

function save(){ try{ localStorage.setItem('cz_status', JSON.stringify(status)); }catch(e){} }

function setMode(m){
  currentMode = m;
  document.querySelector('main').className = m === 'list' ? 'list-view' : '';
  document.getElementById('btn-grid').className = 'mode-btn' + (m==='grid'?' active':'');
  document.getElementById('btn-list').className = 'mode-btn' + (m==='list'?' active':'');
  render();
}

function markWord(i, st, ev){
  ev.stopPropagation();
  if(status[i] === st) delete status[i]; else status[i] = st;
  save(); updateStats(); render();
}

function toggleExpand(i){
  expandedIdx = expandedIdx === i ? -1 : i;
  render();
}

function updateStats(){
  const known = Object.values(status).filter(v=>v==='known').length;
  const learning = Object.values(status).filter(v=>v==='learning').length;
  document.getElementById('s-known').textContent = known;
  document.getElementById('s-learning').textContent = learning;
  const pct = Math.round(known / vocab.length * 100);
  document.getElementById('progress').style.width = pct + '%';
  document.getElementById('progress-text').textContent = known + ' / ' + vocab.length + ' o\'zlashtirildi';
}

function render(){
  const q = document.getElementById('search').value.toLowerCase();
  const sortBy = document.getElementById('sort').value;
  let items = vocab.map((v,i)=>({...v, idx:i})).filter(v=>{
    if(currentCat !== 'all' && v.cat !== currentCat) return false;
    if(q) return v.cz.toLowerCase().includes(q) || v.uz.toLowerCase().includes(q) || v.ru.toLowerCase().includes(q);
    return true;
  });
  if(sortBy==='az') items.sort((a,b)=>a.cz.localeCompare(b.cz));
  else if(sortBy==='known') items.sort((a,b)=>(status[b.idx]==='known'?1:0)-(status[a.idx]==='known'?1:0));
  else if(sortBy==='learning') items.sort((a,b)=>(status[b.idx]==='learning'?1:0)-(status[a.idx]==='learning'?1:0));

  document.getElementById('s-shown').textContent = items.length;
  const grid = document.getElementById('grid');
  const empty = document.getElementById('empty');
  if(!items.length){ grid.innerHTML=''; empty.style.display='block'; return; }
  empty.style.display='none';
  grid.innerHTML = items.map(v=>{
    const st = status[v.idx]||'';
    const exp = expandedIdx === v.idx;
    return `<div class="word-card ${st} ${exp?'expanded':''}" onclick="toggleExpand(${v.idx})">
      <span class="cat-label cat-${v.cat}">${catNames[v.cat]||v.cat}</span>
      <div class="cz-word">${v.cz}</div>
      <div class="uz-word">${v.uz}</div>
      <div class="ru-word">${v.ru}</div>
      <div class="example">${v.ex}</div>
      <div class="mark-btns">
        <button class="mbtn mbtn-known" onclick="markWord(${v.idx},'known',event)">${st==='known'?'✓ Bilaman':'✓ Bildim'}</button>
        <button class="mbtn mbtn-learning" onclick="markWord(${v.idx},'learning',event)">${st==='learning'?'★ O\'rganayotgan':'★ O\'rganaman'}</button>
        ${st?`<button class="mbtn mbtn-reset" onclick="markWord(${v.idx},null,event)">✕ Bekor</button>`:''}
      </div>
    </div>`;
  }).join('');
}

function buildCatBar(){
  const counts = {};
  vocab.forEach(v=>{ counts[v.cat]=(counts[v.cat]||0)+1; });
  const bar = document.getElementById('cat-bar');
  const cats = ['all',...Object.keys(catNames).filter(k=>k!=='all')];
  bar.innerHTML = cats.map(c=>`<button class="cat-btn ${c===currentCat?'active':''}" onclick="filterCat('${c}',this)">${catNames[c]||c}${c!=='all'?` <span class="count-badge">${counts[c]||0}</span>`:` <span class="count-badge">${vocab.length}</span>`}</button>`).join('');
}

function filterCat(cat, el){
  currentCat = cat;
  document.querySelectorAll('.cat-btn').forEach(b=>b.classList.remove('active'));
  el.classList.add('active');
  expandedIdx = -1;
  render();
}

document.getElementById('s-total').textContent = vocab.length;
buildCatBar();
updateStats();
render();
</script>
</body>
</html>
