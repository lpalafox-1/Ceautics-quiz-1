<!DOCTYPE html>  
<html lang="en">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Pharmaceutics Quiz</title>  
    <script src="https://cdn.tailwindcss.com"></script>  
    <link rel="preconnect" href="https://fonts.googleapis.com">  
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">  
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css" rel="stylesheet">  
    <style>  
        body {  
            font-family: 'Inter', sans-serif;  
            background-color: #f0f4f8;  
            display: flex;  
            justify-content: center;  
            align-items: center;  
            min-height: 100vh;  
            padding: 1rem;  
        }  
        .quiz-container {  
            max-width: 900px;  
            width: 100%;  
            background-color: #ffffff;  
            border-radius: 1.5rem;  
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.1);  
            padding: 2rem;  
            transition: all 0.3s ease-in-out;  
            border: 1px solid #e2e8f0;  
        }  
        .btn {  
            padding: 0.75rem 1.5rem;  
            border-radius: 9999px;  
            font-weight: 600;  
            transition: all 0.2s ease-in-out;  
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);  
        }  
        .btn-green {  
            background-color: #22c55e;  
            color: white;  
        }  
        .btn-green:hover {  
            background-color: #16a34a;  
            transform: translateY(-2px);  
            box-shadow: 0 6px 10px rgba(0, 0, 0, 0.15);  
        }  
        .btn-red {  
            background-color: #ef4444;  
            color: white;  
        }  
        .btn-red:hover {  
            background-color: #dc2626;  
            transform: translateY(-2px);  
            box-shadow: 0 6px 10px rgba(0, 0, 0, 0.15);  
        }  
        .btn-purple {  
            background-color: #a855f7;  
            color: white;  
        }  
        .btn-purple:hover {  
            background-color: #9333ea;  
            transform: translateY(-2px);  
            box-shadow: 0 6px 10px rgba(0, 0, 0, 0.15);  
        }  
        .btn-secondary {  
            background-color: #e5e7eb;  
            color: #4b5563;  
        }  
        .btn-secondary:hover {  
            background-color: #d1d5db;  
            transform: translateY(-2px);  
            box-shadow: 0 6px 10px rgba(0, 0, 0, 0.15);  
        }  
        .choice-btn {  
            width: 100%;  
            text-align: left;  
            padding: 1rem 1.5rem;  
            border-radius: 0.75rem;  
            border: 1px solid #d1d5db;  
            background-color: #f9fafb;  
            transition: all 0.2s ease-in-out;  
            box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);  
        }  
        .choice-btn:hover {  
            background-color: #e5e7eb;  
            border-color: #9ca3af;  
        }  
        .choice-btn.selected {  
            background-color: #dbeafe;  
            border-color: #3b82f6;  
            box-shadow: 0 2px 4px rgba(59, 130, 246, 0.2);  
        }  
        .feedback {  
            margin-top: 1rem;  
            padding: 1rem;  
            border-radius: 0.75rem;  
            font-weight: 600;  
            transition: all 0.3s ease-in-out;  
            box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.06);  
        }  
        .feedback.correct {  
            background-color: #d1fae5;  
            color: #065f46;  
        }  
        .feedback.incorrect {  
            background-color: #fee2e2;  
            color: #991b1b;  
        }  
        .question-header {  
            background-color: #60a5fa;  
            color: white;  
            padding: 1rem 2rem;  
            border-radius: 1rem 1rem 0 0;  
            margin: -2rem -2rem 2rem -2rem;  
            text-align: center;  
        }  
    </style>  
</head>  
<body class="bg-gray-100 flex items-center justify-center min-h-screen p-4 sm:p-6">  
    <div id="quiz-app" class="quiz-container">  
        <!-- Main menu screen -->  
        <div id="main-menu" class="text-center p-8">  
            <h1 class="text-4xl sm:text-5xl font-extrabold text-gray-800 mb-4">Pharmaceutics Quiz 1 Practice</h1>  
            <p class="text-lg text-gray-600 mb-8">A Study Tool for <span class="font-bold">PSCI 71303 Pharmaceutics I</span></p>  
            <p class="text-lg text-gray-600 mb-8">Test your knowledge of pharmaceutics concepts with different modes. Each quiz consists of 10 questions.  
            <span id="question-pool-info" class="block mt-2 text-sm text-gray-500"></span></p>  
            <div class="space-y-4">  
                <button id="easy-mode-btn" class="btn btn-green w-full sm:w-auto transform hover:scale-105 duration-300">Easy Mode</button>  
                <button id="hard-mode-btn" class="btn btn-red w-full sm:w-auto transform hover:scale-105 duration-300">Hard Mode</button>  
                <button id="expert-mode-btn" class="btn btn-purple w-full sm:w-auto transform hover:scale-105 duration-300">Expert Mode</button>  
            </div>  
        </div>  
  
        <!-- Quiz screen -->  
        <div id="quiz-screen" class="hidden">  
            <div class="question-header mb-8 rounded-t-lg">  
                <h2 id="mode-title" class="text-3xl font-bold"></h2>  
            </div>  
            <div class="flex justify-between items-center mb-6">  
                <div class="text-xl font-medium text-gray-700">Question <span id="current-q-number">1</span> of <span id="total-questions">10</span></div>  
                <div class="text-lg font-medium text-gray-700">Score: <span id="score">0</span></div>  
            </div>  
            <div id="question-card" class="bg-gray-50 p-6 sm:p-8 rounded-lg mb-6 shadow-md border border-gray-200">  
                <p id="question-text" class="text-xl sm:text-2xl font-semibold text-gray-800 mb-4"></p>  
                <div id="choices-container" class="space-y-4"></div>  
            </div>  
            <div id="feedback-message" class="feedback hidden"></div>  
            <div class="flex justify-between items-center mt-6">  
                <button id="back-btn" class="btn btn-secondary"><i class="fas fa-arrow-left mr-2"></i>Previous Question</button>  
                <button id="check-btn" class="btn btn-secondary">Check Answer</button>  
                <button id="next-btn" class="btn btn-green hidden">Next Question<i class="fas fa-arrow-right ml-2"></i></button>  
                <button id="main-menu-btn" class="btn btn-secondary"><i class="fas fa-home mr-2"></i>Main Menu</button>  
            </div>  
        </div>  
  
        <!-- Results screen -->  
        <div id="results-screen" class="hidden text-center p-8">  
            <h2 class="text-4xl font-extrabold text-gray-800 mb-4">Quiz Complete!</h2>  
            <p class="text-lg text-gray-600 mb-2">You finished the quiz.</p>  
            <p class="text-2xl font-bold text-gray-700 mb-6">Your final score is: <span id="final-score" class="text-blue-600"></span></p>  
            <div class="space-y-4">  
                <button id="restart-btn" class="btn btn-green w-full sm:w-auto transform hover:scale-105 duration-300">Play Again</button>  
            </div>  
        </div>  
          
        <!-- Expert Mode screen -->  
        <div id="expert-screen" class="hidden text-center p-8">  
            <h2 class="text-4xl font-extrabold text-gray-800 mb-4">Expert Mode</h2>  
            <p class="text-lg text-gray-600 mb-8">This mode is a collaboration! Please contact me on GroupMe for suggestions on the content and questions for the expert level.</p>  
            <div class="space-y-4">  
                <button id="expert-back-btn" class="btn btn-secondary w-full sm:w-auto transform hover:scale-105 duration-300">Back to Main Menu</button>  
            </div>  
        </div>  
    </div>  
  
    <script>  
        document.addEventListener('DOMContentLoaded', () => {  
            // A total of 10 questions will be selected from these pools for each quiz round.  
            const quizSize = 10;  
  
            const easyQuestions = [  
                { type: 'multiple-choice', question: 'What is the primary purpose of the **active pharmaceutical ingredient (API)** in a drug?', choices: ['To act as a filler', 'The primary component responsible for the intended therapeutic effect', 'To make the drug taste better', 'To bind the tablet together'], answer: 'The primary component responsible for the intended therapeutic effect' },  
                { type: 'true-false', question: 'True or False: According to your class materials, one of the key qualities of an ideal dosage form is being comfortable and palatable to the patient.', choices: ['True', 'False'], answer: 'True' },  
                { type: 'short-answer', question: 'According to the provided materials, what is the term for any component of a medicinal product other than the active substance(s)?', answer: 'Excipient' },  
                { type: 'multiple-choice', question: 'Based on the provided materials, what is a key reason a manufacturer might prepare a drug in more than one dosage form?', choices: ['To reduce manufacturing costs', 'To extend the drug\'s shelf life', 'To allow for different routes of administration', 'To comply with FDA labeling regulations'], answer: 'To allow for different routes of administration' },  
                { type: 'multiple-choice', question: 'Excipients are substances that are not the active pharmaceutical ingredient. What is an example of a specific function an excipient can perform?', choices: ['To provide the therapeutic effect', 'To improve the drug\'s stability', 'To determine the drug\'s half-life', 'To act as the drug\'s primary container'], answer: 'To improve the drug\'s stability' },  
                { type: 'multiple-choice', question: 'According to the Food, Drug, and Cosmetic Act of 1938, which of the following is **not** a defined use for a drug?', choices: ['Diagnosis', 'Nutrition', 'Treatment', 'Prevention'], answer: 'Nutrition' },  
                { type: 'short-answer', question: 'What is the term for a drug product in a specific form and strength intended for administration?', answer: 'Dosage form' },  
                { type: 'true-false', question: 'True or False: The active pharmaceutical ingredient (API) is an inactive substance used in the manufacture of a drug.', choices: ['True', 'False'], answer: 'False' },  
                { type: 'multiple-choice', question: 'What is the main purpose of a drug dosage form?', choices: ['To administer an effective and safe drug dose to a patient.', 'To make the drug more soluble in water.', 'To prevent the drug from being absorbed too quickly.', 'To standardize the color and shape of the medication.'], answer: 'To administer an effective and safe drug dose to a patient.' },  
                { type: 'short-answer', question: 'What is the acronym for the act that defines a drug?', answer: 'FD&C Act' },  
                { type: 'multiple-choice', question: 'According to the principles of ideal dosage form design, which quality is most likely a primary concern when a patient finds a medication unpleasant to taste?', choices: ['Drug stability', 'Patient palatability', 'Drug release rate', 'Manufacturing cost'], answer: 'Palatability' },  
                { type: 'multiple-choice', question: 'Which factor of dosage form design ensures a drug remains effective over its shelf life?', choices: ['Stability', 'Patient compliance', 'Route of administration', 'Bioavailability'], answer: 'Stability' },  
                { type: 'short-answer', question: 'What is the acronym that represents the four stages a drug goes through in the body: Absorption, Distribution, Metabolism, and Excretion?', answer: 'ADME' },  
                { type: 'multiple-choice', question: 'What does T(max) represent on a plasma drug concentration-time curve?', choices: ['The time the drug was administered', 'The time it takes for the drug to be eliminated from the body', 'The time it takes to reach maximum drug concentration in the plasma', 'The time it takes to reach a steady state'], answer: 'The time it takes to reach maximum drug concentration in the plasma' },  
                { type: 'multiple-choice', question: 'Which of the following is an example of a systemic drug effect?', choices: ['An antifungal cream applied to the skin', 'A medicated eye drop for a specific eye infection', 'An oral tablet for a headache', 'A nasal spray for local congestion'], answer: 'An oral tablet for a headache' },  
                { type: 'multiple-choice', question: 'What does AUC stand for in the context of pharmacokinetics?', choices: ['Active Unit Count', 'Area Under the Curve', 'Absorption Uniformity Constant', 'Average User Concentration'], answer: 'Area Under the Curve' },  
                { type: 'multiple-choice', question: 'Which of the following describes the process of extemporaneous compounding?', choices: ['Mass-producing a standardized drug', 'Creating a customized medication for an individual patient', 'The process of drug metabolism in the liver', 'Designing the drug’s primary container'], answer: 'Creating a customized medication for an individual patient' },  
                { type: 'short-answer', question: 'What is the term for a medication that is designed to be absorbed into the bloodstream from the site of administration and transported to a distant site of action?', answer: 'Systemic' },  
                // New Easy Mode Questions  
                { type: 'multiple-choice', question: 'Which of the following is an example of an **enteral** route of drug administration?', choices: ['Subcutaneous injection', 'Oral tablet', 'Inhaler', 'Transdermal patch'], answer: 'Oral tablet' },  
                { type: 'true-false', question: 'True or False: The goal of biopharmaceutics is to control the drug\'s properties for consistent delivery and performance.', choices: ['True', 'False'], answer: 'True' },  
                { type: 'short-answer', question: 'What is the term for the study of the fate of a drug in the body, encompassing absorption, distribution, metabolism, and excretion?', answer: 'Pharmacokinetics' },  
            ];  
  
            const hardQuestions = [  
                { type: 'multiple-choice', question: 'In the "speed trap" analogy, what does the "speed trap" itself represent in the human body\'s processing of a drug?', choices: ['Drug elimination', 'The first-pass effect', 'Drug distribution', 'Drug absorption'], answer: 'The first-pass effect' },  
                { type: 'multiple-choice', question: 'What is the average time it takes for a new medicine to be developed and approved?', choices: ['2-3 years', '5-8 years', '10-15 years', '20-25 years'], answer: '10-15 years' },  
                { type: 'multiple-choice', question: 'In the "water cooler" analogy for drug absorption, why does the flow rate of water decrease over time? **Assume the spigot size is normal and does not change.**', choices: ['The amount of water in the cooler is too small', 'The pressure driving the flow decreases as the water level drops', 'The flow rate is constant throughout', 'The water gets colder over time, slowing down the flow'], answer: 'The pressure driving the flow decreases as the water level drops' },  
                { type: 'multiple-choice', question: 'In the context of the Biopharmaceutics dosing curves, what does the **Area Under the Curve (AUC)** physically represent?', choices: ['The time at which the maximum concentration is reached', 'The maximum peak height concentration of the drug', 'The rate and extent of drug absorption', 'The total drug exposure to the patient over time'], answer: 'The total drug exposure to the patient over time' },  
                { type: 'short-answer', question: 'Which stage of the ADME process is responsible for drug elimination via the kidneys, lungs, or biliary system?', answer: 'Excretion' },  
                { type: 'short-answer', question: 'Which stage of the ADME process is primarily responsible for drug processing in the liver?', answer: 'Metabolism' },  
                { type: 'multiple-choice', question: 'An excipient is an inactive ingredient. Why can it **not** perform the function of metabolizing a drug in the liver?', choices: ['Excipients are only found in solid dosage forms.', 'Metabolism is a physiological process performed by the body, not an ingredient.', 'The FDA prohibits excipients from having any active function.', 'Excipients are eliminated before reaching the liver.'], answer: 'Metabolism is a physiological process performed by the body, not an ingredient.' },  
                { type: 'multiple-choice', question: 'Based on the provided graphs, describe the physical meaning of the term C(max).', choices: ['The point at which the drug is completely eliminated from the body.', 'The time it takes for the drug concentration to reach half of its maximum value.', 'The maximum (peak) drug concentration reached in the plasma after administration.', 'The total amount of drug administered to the patient.'], answer: 'The maximum (peak) drug concentration reached in the plasma after administration.' },  
                { type: 'multiple-choice', question: 'A drug administered intravenously (IV) bypasses which of the following?', choices: ['Absorption and metabolism', 'Metabolism and excretion', 'Distribution and absorption', 'Absorption and first-pass metabolism'], answer: 'Absorption and first-pass metabolism' },  
                { type: 'multiple-choice', question: 'Why is bioavailability of an intravenously (IV) administered drug considered to be 100%?', choices: ['Because it is the most stable dosage form.', 'Because it bypasses the digestive system and enters the bloodstream directly.', 'Because it is easier to manufacture.', 'Because it has the highest drug concentration.'], answer: 'Because it bypasses the digestive system and enters the bloodstream directly.' },  
                { type: 'multiple-choice', question: 'What is the key difference between **bioavailability** and **bioequivalence**?', choices: ['Bioavailability is the rate and extent to which an active drug becomes available at the site of action, while bioequivalence is the comparison of bioavailabilities between different formulations of the same drug.', 'Bioavailability measures a drug\'s safety, while bioequivalence measures its efficacy.', 'Bioavailability is a property of the drug itself, while bioequivalence is a property of the dosage form.', 'Bioavailability refers to a drug\'s effect in the body, while bioequivalence refers to its effect in the bloodstream.'], answer: 'Bioavailability is the rate and extent to which an active drug becomes available at the site of action, while bioequivalence is the comparison of bioavailabilities between different formulations of the same drug.' },  
                { type: 'multiple-choice', question: 'Which of the following is not one of the pre-marketing phases of clinical trials, according to your materials?', choices: ['Phase I', 'Phase II', 'Phase III', 'Phase IV'], answer: 'Phase IV' },  
                { type: 'short-answer', question: 'In the context of pharmacokinetics, what is the term for the drug movement from the administration site into the bloodstream?', answer: 'Absorption' },  
                { type: 'multiple-choice', question: 'The lower C(max) and delayed T(max) for an orally administered drug compared to an IV drug is primarily due to which process?', choices: ['Elimination', 'Metabolism', 'Absorption', 'Distribution'], answer: 'Absorption' },  
                { type: 'multiple-choice', question: 'What is the term for the process where a solid drug substance becomes suspended or dissolved within a liquid medium, a crucial first step for many oral drugs?', choices: ['Metabolism', 'Excretion', 'Dissolution', 'Distribution'], answer: 'Dissolution' },  
                { type: 'true-false', question: 'True or False: The rate of drug dissolution is directly proportional to the surface area of the solid drug.', choices: ['True', 'False'], answer: 'True' },  
                { type: 'multiple-choice', question: 'What is the term for a drug that demonstrates bioequivalence to a reference listed drug and is expected to have the same therapeutic effect and safety profile?', choices: ['Brand-name drug', 'Biosimilar', 'Generic drug', 'OTC drug'], answer: 'Generic drug' }  
            ];  
  
            const state = {  
                questions: [],  
                currentQuestionIndex: 0,  
                score: 0,  
                mode: '',  
                answeredCorrectly: [] // New array to track questions answered correctly  
            };  
  
            const mainMenu = document.getElementById('main-menu');  
            const quizScreen = document.getElementById('quiz-screen');  
            const resultsScreen = document.getElementById('results-screen');  
            const expertScreen = document.getElementById('expert-screen');  
            const modeTitle = document.getElementById('mode-title');  
            const questionText = document.getElementById('question-text');  
            const choicesContainer = document.getElementById('choices-container');  
            const feedbackMessage = document.getElementById('feedback-message');  
            const currentQNumber = document.getElementById('current-q-number');  
            const totalQNumber = document.getElementById('total-questions');  
            const scoreSpan = document.getElementById('score');  
            const finalScoreSpan = document.getElementById('final-score');  
            const questionPoolInfo = document.getElementById('question-pool-info');  
  
            const easyModeBtn = document.getElementById('easy-mode-btn');  
            const hardModeBtn = document.getElementById('hard-mode-btn');  
            const expertModeBtn = document.getElementById('expert-mode-btn');  
            const backBtn = document.getElementById('back-btn');  
            const checkBtn = document.getElementById('check-btn');  
            const nextBtn = document.getElementById('next-btn');  
            const restartBtn = document.getElementById('restart-btn');  
            const expertBackBtn = document.getElementById('expert-back-btn');  
            const mainMenuBtn = document.getElementById('main-menu-btn');  
  
            function startQuiz(mode) {  
                state.mode = mode;  
                const questionPool = mode === 'Easy Mode' ? easyQuestions : hardQuestions;  
                // Select a random subset of 10 questions  
                state.questions = shuffleArray([...questionPool]).slice(0, quizSize);  
                state.currentQuestionIndex = 0;  
                state.score = 0;  
                state.answeredCorrectly = [];  
                  
                modeTitle.textContent = mode;  
                totalQNumber.textContent = state.questions.length;  
                mainMenu.classList.add('hidden');  
                quizScreen.classList.remove('hidden');  
                displayQuestion();  
            }  
  
            function displayQuestion() {  
                if (state.currentQuestionIndex >= state.questions.length) {  
                    showResults();  
                    return;  
                }  
                const q = state.questions[state.currentQuestionIndex];  
                  
                currentQNumber.textContent = state.currentQuestionIndex + 1;  
                scoreSpan.textContent = state.score;  
                questionText.innerHTML = q.question;  
                choicesContainer.innerHTML = '';  
                feedbackMessage.classList.add('hidden');  
                checkBtn.classList.remove('hidden');  
                nextBtn.classList.add('hidden');  
                  
                if (state.currentQuestionIndex === 0) {  
                    backBtn.classList.add('hidden');  
                } else {  
                    backBtn.classList.remove('hidden');  
                }  
  
                if (q.type === 'multiple-choice' || q.type === 'true-false') {  
                    q.choices.forEach(choice => {  
                        const button = document.createElement('button');  
                        button.textContent = choice;  
                        button.className = 'choice-btn';  
                        button.addEventListener('click', () => selectChoice(button));  
                        choicesContainer.appendChild(button);  
                    });  
                } else if (q.type === 'short-answer') {  
                    const input = document.createElement('input');  
                    input.type = 'text';  
                    input.placeholder = 'Type your answer here...';  
                    input.className = 'w-full p-3 rounded-md border border-gray-300 focus:outline-none focus:ring-2 focus:ring-blue-500';  
                    choicesContainer.appendChild(input);  
                }  
            }  
  
            function selectChoice(selectedButton) {  
                const buttons = choicesContainer.querySelectorAll('.choice-btn');  
                buttons.forEach(btn => btn.classList.remove('selected'));  
                selectedButton.classList.add('selected');  
            }  
  
            function checkAnswer() {  
                const q = state.questions[state.currentQuestionIndex];  
                let userAnswer;  
                let isCorrect;  
  
                if (q.type === 'multiple-choice' || q.type === 'true-false') {  
                    const selectedButton = choicesContainer.querySelector('.choice-btn.selected');  
                    if (!selectedButton) {  
                        feedbackMessage.textContent = 'Please select an answer.';  
                        feedbackMessage.className = 'feedback incorrect';  
                        feedbackMessage.classList.remove('hidden');  
                        return;  
                    }  
                    userAnswer = selectedButton.textContent;  
                    isCorrect = userAnswer === q.answer;  
                } else if (q.type === 'short-answer') {  
                    const input = choicesContainer.querySelector('input');  
                    userAnswer = input.value.trim();  
                    if (Array.isArray(q.answer)) {  
                        isCorrect = q.answer.some(correct => correct.toLowerCase() === userAnswer.toLowerCase());  
                    } else {  
                        isCorrect = userAnswer.toLowerCase() === q.answer.toLowerCase();  
                    }  
                }  
  
                if (isCorrect) {  
                    // Only increment score if this question has not been answered correctly before  
                    if (!state.answeredCorrectly.includes(state.currentQuestionIndex)) {  
                        state.score++;  
                        state.answeredCorrectly.push(state.currentQuestionIndex);  
                    }  
                    feedbackMessage.textContent = 'Correct! Great job.';  
                    feedbackMessage.className = 'feedback correct';  
                } else {  
                    let correctAnswerText;  
                    if (Array.isArray(q.answer)) {  
                         correctAnswerText = `The correct answers are: ${q.answer.join(' or ')}.`;  
                    } else {  
                        correctAnswerText = `The correct answer is: ${q.answer}.`;  
                    }  
                    feedbackMessage.textContent = `Incorrect. ${correctAnswerText}`;  
                    feedbackMessage.className = 'feedback incorrect';  
                }  
                feedbackMessage.classList.remove('hidden');  
  
                choicesContainer.querySelectorAll('button, input').forEach(el => el.disabled = true);  
                checkBtn.classList.add('hidden');  
                nextBtn.classList.remove('hidden');  
                scoreSpan.textContent = state.score;  
  
                if (q.type !== 'short-answer') {  
                    choicesContainer.querySelectorAll('button').forEach(btn => {  
                        if (btn.textContent === q.answer) {  
                            btn.style.backgroundColor = '#d1fae5';  
                            btn.style.borderColor = '#34d399';  
                        }  
                        if (btn.textContent === userAnswer && !isCorrect) {  
                            btn.style.backgroundColor = '#fee2e2';  
                            btn.style.borderColor = '#f87171';  
                        }  
                    });  
                }  
            }  
              
            function nextQuestion() {  
                state.currentQuestionIndex++;  
                displayQuestion();  
            }  
  
            function previousQuestion() {  
                if (state.currentQuestionIndex > 0) {  
                    state.currentQuestionIndex--;  
                    displayQuestion();  
                }  
            }  
  
            function showResults() {  
                quizScreen.classList.add('hidden');  
                resultsScreen.classList.remove('hidden');  
                finalScoreSpan.textContent = `${state.score} / ${state.questions.length}`;  
            }  
              
            function showMainMenu() {  
                quizScreen.classList.add('hidden');  
                resultsScreen.classList.add('hidden');  
                expertScreen.classList.add('hidden');  
                mainMenu.classList.remove('hidden');  
            }  
              
            function showExpertScreen() {  
                mainMenu.classList.add('hidden');  
                expertScreen.classList.remove('hidden');  
            }  
  
            function restartQuiz() {  
                showMainMenu();  
            }  
  
            // Event listeners  
            easyModeBtn.addEventListener('click', () => startQuiz('Easy Mode'));  
            hardModeBtn.addEventListener('click', () => startQuiz('Hard Mode'));  
            expertModeBtn.addEventListener('click', showExpertScreen);  
            backBtn.addEventListener('click', previousQuestion);  
            mainMenuBtn.addEventListener('click', showMainMenu);  
            checkBtn.addEventListener('click', checkAnswer);  
            nextBtn.addEventListener('click', nextQuestion);  
            restartBtn.addEventListener('click', restartQuiz);  
            expertBackBtn.addEventListener('click', showMainMenu);  
  
            function shuffleArray(array) {  
                for (let i = array.length - 1; i > 0; i--) {  
                    const j = Math.floor(Math.random() * (i + 1));  
                    [array[i], array[j]] = [array[j], array[i]];  
                }  
                return array;  
            }  
  
            // Display question pool info on page load  
            const allQuestions = [...easyQuestions, ...hardQuestions];  
            const uniqueQuestions = new Set(allQuestions.map(q => q.question));  
            const totalQuestionsInPool = uniqueQuestions.size;  
            questionPoolInfo.textContent = `There are ${easyQuestions.length} questions in Easy Mode and ${hardQuestions.length} questions in Hard Mode.`;  
  
        });  
    </script>  
</body>  
</html>  
