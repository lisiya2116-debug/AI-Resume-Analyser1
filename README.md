
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Resume Analyser</title>

<!-- PDF.js library -->
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f1f5f9;
    color: #1e293b;
}

header {
    background: #172554;
    color: white;
    padding: 25px;
    text-align: center;
}

header h1 {
    margin-bottom: 10px;
}

header p {
    color: #cbd5e1;
}

.container {
    max-width: 850px;
    margin: 35px auto;
    padding: 20px;
}

.card {
    background: white;
    padding: 25px;
    margin-bottom: 22px;
    border-radius: 12px;
    box-shadow: 0 4px 15px rgba(0,0,0,0.07);
}

h2 {
    color: #172554;
    margin-bottom: 18px;
}

label {
    display: block;
    font-weight: bold;
    margin: 15px 0 10px;
}

input[type="file"], textarea {
    width: 100%;
    padding: 13px;
    border: 1px solid #cbd5e1;
    border-radius: 7px;
    background: white;
}

textarea {
    height: 160px;
    resize: vertical;
}

button {
    width: 100%;
    padding: 14px;
    background: #2563eb;
    color: white;
    border: none;
    border-radius: 7px;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    margin-top: 20px;
}

button:hover {
    background: #1d4ed8;
}

button:disabled {
    opacity: 0.6;
    cursor: wait;
}

#result {
    display: none;
}

.score {
    text-align: center;
    padding: 25px;
    background: #eff6ff;
    border-radius: 10px;
    margin-bottom: 20px;
}

.score h1 {
    font-size: 48px;
    color: #2563eb;
}

.result-section {
    margin-top: 20px;
}

.result-section h3 {
    margin-bottom: 12px;
}

.skill {
    display: inline-block;
    padding: 8px 12px;
    margin: 5px;
    border-radius: 20px;
    font-size: 13px;
}

.matched {
    background: #dcfce7;
    color: #166534;
}

.missing {
    background: #fee2e2;
    color: #991b1b;
}

.info {
    color: #64748b;
    font-size: 13px;
    margin-top: 10px;
}

footer {
    text-align: center;
    padding: 20px;
    color: #64748b;
}
</style>
</head>

<body>

<header>
    <h1>AI Resume Analyser</h1>
    <p>Smart Resume Analysis & Job Matching</p>
</header>

<div class="container">

    <div class="card">
        <h2>Upload Your Resume</h2>

        <label>Select Resume (PDF)</label>
        <input type="file" id="resume" accept=".pdf">

        <p class="info">Upload a PDF resume to extract your skills and details.</p>
    </div>

    <div class="card">
        <h2>Job Description</h2>

        <label>Paste Job Description</label>
        <textarea id="jobDescription"
        placeholder="Paste the job description here..."></textarea>

        <button id="analyseBtn" onclick="analyseResume()">
            Analyse Resume
        </button>
    </div>

    <div class="card" id="result">

        <h2>Resume Analysis Report</h2>

        <div class="score">
            <p>Resume Match Score</p>
            <h1 id="percentage">0%</h1>
            <p id="scoreText">Job Compatibility</p>
        </div>

        <div class="result-section">
            <h3>Matched Keywords</h3>
            <div id="matchedSkills"></div>
        </div>

        <div class="result-section">
            <h3>Missing Keywords</h3>
            <div id="missingSkills"></div>
        </div>

        <div class="result-section">
            <h3>Resume Summary</h3>
            <p id="summary"></p>
        </div>

        <button onclick="resetAnalysis()">Analyse Another Resume</button>

        <p class="info">
            This is a keyword-based demo, not a full AI or LLM evaluation.
        </p>

    </div>

</div>

<footer>
    <p>AI Resume Analyser | Built with HTML, CSS & JavaScript</p>
</footer>

<script>

pdfjsLib.GlobalWorkerOptions.workerSrc =
"https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

async function analyseResume() {

    const file = document.getElementById("resume").files[0];
    const jobDescription =
    document.getElementById("jobDescription").value.trim();

    const button = document.getElementById("analyseBtn");

    if (!file) {
        alert("Please upload your resume PDF.");
        return;
    }

    if (file.type !== "application/pdf") {
        alert("Please upload a PDF file.");
        return;
    }

    if (!jobDescription) {
        alert("Please enter a Job Description.");
        return;
    }

    button.disabled = true;
    button.textContent = "Analysing...";

    try {

        const arrayBuffer = await file.arrayBuffer();

        const pdf = await pdfjsLib.getDocument({
            data: arrayBuffer
        }).promise;

        let resumeText = "";

        for (let i = 1; i <= pdf.numPages; i++) {

            const page = await pdf.getPage(i);
            const content = await page.getTextContent();

            resumeText += content.items
                .map(item => item.str)
                .join(" ") + " ";
        }

        if (!resumeText.trim()) {
            throw new Error("No readable text found in this PDF.");
        }

        compareResume(resumeText, jobDescription);

    } catch (error) {

        alert("Analysis failed: " + error.message);

    } finally {

        button.disabled = false;
        button.textContent = "Analyse Resume";

    }
}

function compareResume(resumeText, jobDescription) {

    const skills = [
        "python", "java", "javascript", "html", "css",
        "sql", "mysql", "react", "node.js", "machine learning",
        "deep learning", "artificial intelligence", "llm",
        "communication", "leadership", "teamwork",
        "problem solving", "data analysis", "excel",
        "c++", "c", "django", "flask", "git",
        "aws", "cloud computing", "power bi",
        "data structures", "software development",
        "project management", "api", "testing"
    ];

    const resume = resumeText.toLowerCase();
    const jd = jobDescription.toLowerCase();

    // Identify skills and keywords mentioned in the job description
    const jobSkills = skills.filter(skill =>
        jd.includes(skill)
    );

    // Identify skills found in the resume
    const matched = jobSkills.filter(skill =>
        resume.includes(skill)
    );

    const missing = jobSkills.filter(skill =>
        !resume.includes(skill)
    );

    // Calculate matching percentage
    const score = jobSkills.length === 0
        ? 0
        : Math.round((matched.length / jobSkills.length) * 100);

    document.getElementById("percentage").textContent =
        score + "%";

    document.getElementById("scoreText").textContent =
        score >= 75 ? "Good Job Match" :
        score >= 40 ? "Moderate Job Match" :
        "Needs Improvement";

    document.getElementById("matchedSkills").innerHTML =
        matched.length
        ? matched.map(s =>
            `<span class="skill matched">${escapeHTML(s)}</span>`
          ).join("")
        : "No matching keywords found.";

    document.getElementById("missingSkills").innerHTML =
        missing.length
        ? missing.map(s =>
            `<span class="skill missing">${escapeHTML(s)}</span>`
          ).join("")
        : "No missing keywords found.";

    document.getElementById("summary").textContent =
        `Your resume contains ${matched.length} matching keywords
        out of ${jobSkills.length} job description keywords.
        Your keyword match score is ${score}%.`;

    document.getElementById("result").style.display = "block";

    document.getElementById("result").scrollIntoView({
        behavior: "smooth"
    });
}

function escapeHTML(text) {
    return text.replace(/[&<>"']/g, char => ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;"
    })[char]);
}

function resetAnalysis() {

    document.getElementById("resume").value = "";
    document.getElementById("jobDescription").value = "";
    document.getElementById("result").style.display = "none";

    window.scrollTo({
        top: 0,
        behavior: "smooth"
    });
}

</script>

</body>
</html>
