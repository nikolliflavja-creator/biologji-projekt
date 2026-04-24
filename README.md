
<!DOCTYPE html>
<html lang="sq">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Projekti: Sistemi Tretës</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/animate.css/4.1.1/animate.min.css"/>
    <style>
        :root {
            --roze-lehte: #ffe4e1;
            --roze-mesatare: #ffc0cb;
            --roze-erret: #ff8da1;
            --akcent: #d81b60;
            --tekst-zi: #1a1a1a;
        }

        body {
            font-family: 'Segoe UI', Roboto, sans-serif;
            background-color: var(--roze-lehte);
            color: var(--tekst-zi);
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            overflow: hidden;
        }

        .slide-container {
            width: 90%;
            max-width: 1100px;
            background: rgba(255, 255, 255, 0.98);
            padding: 30px;
            border-radius: 30px;
            box-shadow: 0 20px 50px rgba(216, 27, 96, 0.2);
            display: none;
            max-height: 85vh;
            overflow-y: auto;
        }

        .active { display: block; }

        .box-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .info-box {
            background-color: var(--roze-mesatare);
            border: 2px solid var(--roze-erret);
            padding: 20px;
            border-radius: 20px;
            box-shadow: 4px 4px 10px rgba(0,0,0,0.05);
            transition: 0.3s;
        }

        .info-box:hover { transform: scale(1.02); background-color: #ffd1dc; }

        h1, h2 { color: var(--akcent); text-align: center; text-transform: uppercase; letter-spacing: 2px; }
        h4 { color: #880e4f; margin: 0 0 10px 0; border-bottom: 2px solid var(--roze-erret); padding-bottom: 5px; }
        p { line-height: 1.6; font-size: 0.98em; margin: 0; }

        .main-image {
            width: 100%;
            max-height: 300px;
            object-fit: contain;
            border-radius: 15px;
            margin: 20px 0;
            background: white;
            border: 2px solid var(--roze-erret);
        }

        .nav-buttons {
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
        }

        button {
            padding: 12px 30px;
            cursor: pointer;
            background-color: var(--akcent);
            border: none;
            border-radius: 25px;
            font-weight: bold;
            color: white;
            transition: 0.4s;
            text-transform: uppercase;
        }

        button:hover { background-color: #ad1457; transform: translateY(-3px); box-shadow: 0 5px 15px rgba(0,0,0,0.2); }

        .quiz-option {
            display: block;
            margin: 10px 0;
            padding: 12px;
            background: white;
            border: 2px solid var(--roze-erret);
            border-radius: 12px;
            cursor: pointer;
            transition: 0.2s;
        }
        .quiz-option:hover { background: var(--roze-lehte); }

        .video-box {
            border: 2px solid var(--roze-erret);
            border-radius: 20px;
            overflow: hidden;
            background: white;
            height: 250px;
        }

        .video-wrapper {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
            overflow: hidden;
            border-radius: 20px;
            border: 2px solid var(--roze-erret);
            margin-top: 20px;
        }
        
        .video-wrapper iframe, .video-box iframe {
            width: 100%;
            height: 100%;
            border: none;
        }
    </style>
</head>
<body>

<div class="slide-container active animate__animated animate__fadeIn" id="slide1">
    <h1 class="animate__animated animate__backInDown">SISTEMI TRETËS</h1>
    <div class="info-box animate__animated animate__zoomIn animate__delay-1s" style="text-align: center;">
        <h3>Anetarët e Grupit:</h3>
        <p>Flavja, Arsilda, Denisa, Besarda, Megisa, Elizabeta</p>
    </div>
    <div class="info-box animate__animated animate__fadeInUp animate__delay-2s" style="margin-top: 20px;">
        <h3>Objektivat e Projektit:</h3>
        <p>• Analizimi i plotë i organeve dhe funksioneve të tyre.<br>
           • Studimi i proceseve mekanike dhe kimike të tretjes.<br>
           • Identifikimi i rolit jetik të enzimave dhe gjëndrave.<br>
           • Promovimi i një stili jete të shëndetshëm ushqimor.</p>
    </div>
    <div class="nav-buttons" style="justify-content: center;">
        <button class="animate__animated animate__pulse animate__infinite" onclick="move(2)">Fillo Prezantimin 🚀</button>
    </div>
</div>

<div class="slide-container animate__animated animate__fadeIn" id="slide2">
    <h2 class="animate__animated animate__lightSpeedInRight">Organet Kryesore</h2>
    <div class="box-grid">
        <div class="info-box animate__animated animate__fadeInLeft animate__delay-1s">
            <h4>👄 Goja</h4>
            <p>Goja është pika hyrëse ku fillon copëtimi mekanik. Dhëmbët dërrmojnë ushqimin ndërsa pështyma e zbut atë. Gjuha ndihmon në formimin e kafshatës ushqimore për gëlltitje. Enzimat e pështymës nisin zbërthimin e parë të karbohidrateve. Ky proces zgjat vetëm pak sekonda por është jetik.</p>
        </div>
        <div class="info-box animate__animated animate__fadeInLeft animate__delay-2s">
            <h4>📏 Ezofagu</h4>
            <p>Ezofagu lidh zgavrën e gojës me organin e stomakut. Ai punon përmes valëve muskulore të quajtura lëvizje peristaltike. Ushqimi rrëshqet me siguri pa u penguar në rrugëtim. Ai shërben si një tunel kalimi pa ndryshuar përbërjen. Valvula fundore parandalon kthimin e acidit mbrapsht në fyt.</p>
        </div>
        <div class="info-box animate__animated animate__fadeInLeft animate__delay-3s">
            <h4>🧪 Stomaku</h4>
            <p>Stomaku është një fabrikë kimike që përzien lëngjet gastrike. Acidi klorhidrik eliminon bakteret dhe mikrobet që hyjnë. Muskujt e fortë e kthejnë ushqimin në masë kime. Këtu ndodh transformimi i madh i proteinave komplekse ushqimore. Ky organ përgatit ushqimin për fazën tjetër në zorrë.</p>
        </div>
        <div class="info-box animate__animated animate__fadeInLeft animate__delay-4s">
            <h4>🌀 Zorra e Hollë</h4>
            <p>Zorra e hollë është qendra kryesore e absorbimit të vlerave. Ajo ka një gjatësi prej disa metrash për efikasitet. Këtu mbaron tretja e yndyrave, proteinave dhe të gjithë sheqernave. Muret e saj janë të pasura me enë gjaku. Çdo element ushqyes kalon këtu në sistemin tonë qarkullues.</p>
        </div>
        <div class="info-box animate__animated animate__fadeInLeft animate__delay-5s">
            <h4>💩 Zorra e Trashë</h4>
            <p>Zorra e trashë grumbullon mbetjet që trupi nuk i treti. Ajo përthit ujin dhe kripërat minerale duke ngurtësuar mbetjet. Bakteret e dobishme këtu prodhojnë disa lloje vitaminash esenciale. Ky organ siguron eliminimin e rregullt të mbeturinave toksike. Ajo ruan ekuilibrin e lëngjeve në të gjithë organizmin.</p>
        </div>
    </div>
    <div class="nav-buttons">
        <button onclick="move(1)">⬅ Mbrapa</button>
        <button onclick="move(3)">Para ⮕</button>
    </div>
</div>

<div class="slide-container animate__animated animate__zoomIn" id="slide3">
    <h2>Katër Proceset e Tretjes</h2>
    <div class="box-grid">
        <div class="info-box animate__animated animate__bounceIn animate__delay-1s">
            <h4>1. Ingjestimi</h4>
            <p>Ky është akti i marrjes së ushqimit brenda gojës. Ne përdorim shqisat për të vlerësuar cilësinë e tij. Procesi shoqërohet me sekretimin e menjëhershëm të pështymës mbrojtëse. Dhëmbët nisin punën për ta bërë ushqimin të lëvizshëm. Është hapi i parë i domosdoshëm për çdo kafshatë.</p>
        </div>
        <div class="info-box animate__animated animate__bounceIn animate__delay-2s">
            <h4>2. Digjestioni</h4>
            <p>Digjestioni është shpërbërja e plotë fizike dhe kimike ushqimore. Ai përdor acide dhe enzima për të thyer lidhjet. Ky proces fillon në gojë dhe mbaron në zorrë. Pa këtë zbërthim, qelizat nuk do të merrnin asgjë. Energjia jonë varet tërësisht nga ky transformim i madh.</p>
        </div>
        <div class="info-box animate__animated animate__bounceIn animate__delay-3s">
            <h4>3. Absorbimi</h4>
            <p>Absorbimi është kalimi i lëndëve të thjeshta në gjak. Molekulat e vogla kalojnë përmes mureve të zorrës hollë. Ky është momenti kur trupi ushqehet në nivel qelizor. Nutritientët shpërndahen kudo ku trupi ka nevojë për rritje. Pa këtë kalim, ngrënia nuk do të kishte asnjë sens.</p>
        </div>
        <div class="info-box animate__animated animate__bounceIn animate__delay-4s">
            <h4>4. Eliminimi</h4>
            <p>Eliminimi largon gjithçka që nuk mund të tretej nga sistemi. Mbetjet lëvizin drejt pjesës fundore të traktit për dalje. Ky proces mbron trupin nga infeksionet dhe mbeturinat helmuese. Është një cikël pastrimi që duhet të ndodhë rregullisht. Sistemi ynë mbahet i pastër falë këtij mekanizmi natyror.</p>
        </div>
        <div class="video-box animate__animated animate__bounceIn animate__delay-5s">
            <iframe src="https://drive.google.com/file/d/13mGAg2KinW9OpZd5TbnItOLKp_5kCbSB/preview" allow="autoplay" allowfullscreen></iframe>
        </div>
    </div>
    <div class="nav-buttons">
        <button onclick="move(2)">⬅ Mbrapa</button>
        <button onclick="move(4)">Para ⮕</button>
    </div>
</div>

<div class="slide-container animate__animated animate__fadeIn" id="slide4">
    <h2 class="animate__animated animate__heartBeat">Roli i Enzimave Tretëse</h2>
    <div class="info-box animate__animated animate__fadeInRight">
        <p>Enzimat janë proteina biologjike që shpejtojnë çdo reaksion në trup. Amilaza zbërthen niseshtenë, ndërsa pepsina dhe tripsina merren me proteinat e forta. Lipaza është përgjegjëse për shpërbërjen e yndyrave në acide yndyrore të thjeshta. Secila enzimë ka një "çelës" unik për një lloj të caktuar ushqimi. Ato punojnë në sinkron perfekt për të garantuar një tretje pa dhimbje. Pa enzimat, një vakt i vetëm do të kërkonte muaj të tërë për t'u tretur. Ato janë motorët e padukshëm që mundësojnë jetën dhe energjinë tonë vitale. Gjëndrat tona sekretojnë sasi të llogaritura mirë për çdo lloj vakti që hamë.</p>
    </div>
    <iframe 
  src="https://drive.google.com/file/d/1If6sR7iVO9gmXfvurVss2t2S4OOwXMn2/preview" 
  style="width:100%; height:500px; border:none;" 
  allow="autoplay"
  allowfullscreen>
</iframe>
    <div class="nav-buttons">
        <button onclick="move(3)">⬅ Mbrapa</button>
        <button onclick="move(5)">Para ⮕</button>
    </div>
</div>

<div class="slide-container animate__animated animate__slideInUp" id="slide5">
    <h2>Mëlçia dhe Pankreasi</h2>
    <div class="box-grid">
        <div class="info-box animate__animated animate__rotateInDownLeft animate__delay-1s">
            <h4>🌳 Mëlçia</h4>
            <p>Mëlçia është organi që prodhon lëngun e tëmthit për tretje. Ajo shërben si një laborator që filtron helmet nga gjaku. Ky organ ruan glikogjenin dhe vitaminat për raste emergjencash energjetike. Ajo është përgjegjëse për mbi 500 funksione të ndryshme në trup. Pa mëlçinë, sistemi ynë do të mbingarkohej nga toksinat e dëmshme.</p>
        </div>
        <div class="info-box animate__animated animate__rotateInDownRight animate__delay-1s">
            <h4>🔋 Pankreasi</h4>
            <p>Pankreasi prodhon lëngun pankreatik me enzima shumë të fuqishme tretëse. Ai lëshon insulinën direkt në gjak për të rregulluar sheqerin. Lëngjet e tij neutralizojnë aciditetin e lartë që vjen nga stomaku. Ky organ punon pa ndalur për të mbajtur metabolizmin tonë stabël. Funksioni i tij i dyfishtë e bën atë një organ kyç jetësor.</p>
        </div>
    </div>
    
    <div class="video-wrapper animate__animated animate__zoomIn animate__delay-2s">
        <iframe 
  src="https://drive.google.com/file/d/1EyKzalmWXTsxgHx1F1S_rF1ppz-ippS4/preview" 
  style="width:100%; height:500px; border:none;" 
  allow="autoplay"
  allowfullscreen>
</iframe>
    </div>

    <div class="nav-buttons">
        <button onclick="move(4)">⬅ Mbrapa</button>
        <button onclick="move(6)">Para ⮕</button>
    </div>
</div>

<div class="slide-container animate__animated animate__fadeIn" id="slide6">
    <h2 class="animate__animated animate__flip">Përthithja e Lëndëve</h2>
    <div class="info-box animate__animated animate__slideInUp">
        <p>Përthithja ndodh në sipërfaqen e mbuluar me miliona vile të zorrës. Këto vile rrisin në mënyrë dramatike hapësirën e kontaktit me ushqimin e tretur. Nutritientët kalojnë përmes mureve të holla qelizore direkt në enët kapilare. Vitaminat, mineralet dhe aminoacidet nisin udhëtimin e tyre drejt çdo qelize. Ky proces garanton që asnjë molekulë me vlerë të mos shkojë dëm. Energjia e fituar përdoret për të mbajtur zemrën dhe trurin në punë. Pas absorbimit, mbetjet e mbetura kalojnë drejt fazës së fundit të sistemit. Ky është momenti magjik ku ushqimi shndërrohet në pjesë të trupit tonë.</p>
    </div>
    <img src="http://www.panorama.com.al/wp-content/uploads/2019/09/ushqim.jpg" class="main-image animate__animated animate__zoomIn" alt="Perthithja">
    <div class="nav-buttons">
        <button onclick="move(5)">⬅ Mbrapa</button>
        <button onclick="move(7)">Para ⮕</button>
    </div>
</div>

<div class="slide-container animate__animated animate__fadeIn" id="slide7">
    <h2 class="animate__animated animate__swing">Shëndeti dhe Ushqyerja</h2>
    <div class="info-box animate__animated animate__fadeInUp">
        <p>Ushqyerja e shëndetshme është çelësi për një sistem tretës që punon mirë. Fibrat nga frutat dhe perimet parandalojnë kapsllëkun dhe sëmundjet e zorrëve. Uji është i domosdoshëm për të formuar lëngjet tretëse dhe acidet mbrojtëse. Shmangia e ushqimeve shumë të yndyrshme kursen mëlçinë nga lodhja kronike. Vitaminat natyrale ndihmojnë në rigjenerimin e mureve të traktit tonë tretës. Ngrënia në porcione të vogla lehtëson punën e enzimave dhe pankreasit tonë. Një dietë e balancuar na mbron nga diabeti, gastriti dhe obeziteti i tepërt. Shëndeti i vërtetë fillon gjithmonë nga ajo që vendosim në pjatën tonë.</p>
    </div>
    <div class="nav-buttons">
        <button onclick="move(6)">⬅ Mbrapa</button>
        <button onclick="move(8)">Testo Njohuritë 📝</button>
    </div>
</div>

<div class="slide-container animate__animated animate__fadeIn" id="slide8">
    <h2 class="animate__animated animate__tada">🎯 Kuizi Final</h2>
    <div id="quiz" class="animate__animated animate__fadeInUp"></div>
    <div class="nav-buttons">
        <button onclick="move(7)">⬅ Mbrapa</button>
        <button onclick="check()">Shih Rezultatin 🏆</button>
    </div>
</div>

<script>
    function move(n) {
        document.querySelectorAll('.slide-container').forEach(s => {
            s.classList.remove('active', 'animate__animated', 'animate__fadeIn');
        });
        const next = document.getElementById('slide' + n);
        next.classList.add('active', 'animate__animated', 'animate__fadeIn');
        if(n === 8 && !document.getElementById('quiz').innerHTML) loadQuiz();
    }

    const data = [
        { q: "Ku fillon tretja e karbohidrateve?", a: ["Stomak", "Gojë", "Zorrë", "Mëlçi"], c: 1 },
        { q: "Organi që thith ujin e tepërt:", a: ["Ezofagu", "Zorra trashë", "Gojë", "Mëlçi"], c: 1 },
        { q: "Kush prodhon lëngun e tëmthit?", a: ["Pankreasi", "Zemra", "Mëlçia", "Veshka"], c: 2 },
        { q: "Lidhja mes fytit dhe stomakut:", a: ["Zorra", "Ezofagu", "Trakeja", "Vena"], c: 1 },
        { q: "Enzima që zbërthen niseshtenë:", a: ["Pepsina", "Lipaza", "Amilaza", "Tripsina"], c: 2 },
        { q: "Ku ndodh absorbimi i lëndëve?", a: ["Zorrë të hollë", "Gojë", "Ezofag", "Stomak"], c: 0 },
        { q: "Cili organ prodhon insulinën?", a: ["Mëlçia", "Pankreasi", "Zemra", "Truri"], c: 1 },
        { q: "Lëngu gastrik gjendet në:", a: ["Zorrë", "Mëlçi", "Stomak", "Ezofag"], c: 2 },
        { q: "Hapi i tretë i procesit tretës:", a: ["Digjestioni", "Absorbimi", "Ingjestimi", "Eliminimi"], c: 1 },
        { q: "Vilet shërbejnë për:", a: ["Lëvizje", "Mbrojtje", "Përthithje", "Tretje"], c: 2 }
    ];

    function loadQuiz() {
        const qDiv = document.getElementById('quiz');
        data.forEach((item, i) => {
            let html = `<div class="info-box animate__animated animate__fadeInLeft" style="margin-bottom:10px; animation-delay: ${i*0.1}s"><b>${i+1}. ${item.q}</b><br>`;
            item.a.forEach((ans, ai) => {
                html += `<label class="quiz-option"><input type="radio" name="q${i}" value="${ai}"> ${ans}</label>`;
            });
            qDiv.innerHTML += html + `</div>`;
        });
    }

    function check() {
        let s = 0;
        data.forEach((d, i) => {
            const r = document.querySelector(`input[name="q${i}"]:checked`);
            if(r && parseInt(r.value) === d.c) s++;
        });
        alert("Bravo! Ke gjetur " + s + " nga 10 pyetje saktë! ✨");
    }
</script>
</body>
</html>
