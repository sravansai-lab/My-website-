
/* ===== GENERAL SETTINGS ===== */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: 'Segoe UI', Arial, sans-serif;
    background: #f8fbff;
    color: #243247;
    line-height: 1.7;
}

a {
    text-decoration: none;
    color: inherit;
}

/* ===== NAVIGATION ===== */
header {
    background: #ffffff;
    padding: 18px 8%;
    box-shadow: 0 2px 15px rgba(0,0,0,0.05);
    position: sticky;
    top: 0;
    z-index: 100;
}

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
}

nav h2 {
    color: #1685d8;
    font-size: 25px;
    font-weight: 700;
}

nav ul {
    display: flex;
    list-style: none;
    gap: 25px;
    flex-wrap: wrap;
}

nav ul a {
    color: #40516a;
    font-weight: 600;
    transition: 0.3s;
}

nav ul a:hover {
    color: #1685d8;
}

/* ===== HERO SECTION ===== */
.hero {
    min-height: 85vh;
    padding: 100px 8%;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: flex-start;
    background: linear-gradient(120deg, #e8f5ff, #ffffff);
}

.hero h1 {
    font-size: clamp(38px, 6vw, 65px);
    color: #183b61;
    margin-bottom: 12px;
}

.hero h2 {
    font-size: clamp(20px, 3vw, 30px);
    color: #1685d8;
    margin-bottom: 18px;
}

.hero p {
    font-size: 18px;
    color: #617087;
    max-width: 600px;
    margin-bottom: 30px;
}

/* ===== BUTTON ===== */
.btn {
    display: inline-block;
    background: #1685d8;
    color: white;
    padding: 13px 30px;
    border-radius: 8px;
    font-weight: 600;
    transition: 0.3s;
}

.btn:hover {
    background: #0867b3;
    transform: translateY(-3px);
}

/* ===== GENERAL SECTIONS ===== */
section:not(.hero) {
    padding: 85px 8%;
}

section:not(.hero) > h2 {
    font-size: 32px;
    color: #183b61;
    margin-bottom: 30px;
    text-align: center;
}

#about p {
    max-width: 750px;
    margin: auto;
    text-align: center;
    color: #617087;
    font-size: 17px;
}

/* ===== SKILLS ===== */
.skills {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 20px;
}

.skills div {
    background: white;
    padding: 25px 15px;
    text-align: center;
    border: 1px solid #e1effa;
    border-radius: 12px;
    color: #1685d8;
    font-weight: 600;
    box-shadow: 0 5px 20px rgba(20,90,150,0.05);
    transition: 0.3s;
}

.skills div:hover {
    transform: translateY(-5px);
    border-color: #1685d8;
}

/* ===== PROJECTS ===== */
#projects {
    background: #edf6ff;
}

.project {
    background: white;
    padding: 28px;
    margin-bottom: 20px;
    border-radius: 12px;
    border-left: 4px solid #1685d8;
    box-shadow: 0 5px 20px rgba(20,90,150,0.05);
    transition: 0.3s;
}

.project:hover {
    transform: translateY(-4px);
}

.project h3 {
    color: #1685d8;
    font-size: 21px;
    margin-bottom: 8px;
}

.project p {
    color: #617087;
}

/* ===== CONTACT ===== */
#contact {
    text-align: center;
}

#contact p {
    margin: 10px 0;
    color: #617087;
}

#contact a {
    color: #1685d8;
    font-weight: 600;
}

/* ===== FOOTER ===== */
footer {
    background: #183b61;
    color: white;
    text-align: center;
    padding: 22px;
}

/* ===== MOBILE RESPONSIVE ===== */
@media (max-width: 650px) {
    header {
        padding: 15px 5%;
    }

    nav {
        flex-direction: column;
        align-items: flex-start;
    }

    nav ul {
        gap: 12px 18px;
    }

    .hero {
        min-height: 75vh;
        padding: 75px 6%;
    }

    section:not(.hero) {
        padding: 60px 6%;
    }

    section:not(.hero) > h2 {
        font-size: 27px;
    }

    .hero p {
        font-size: 16px;
    }
}
