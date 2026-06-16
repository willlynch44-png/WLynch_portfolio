<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>William Lynch Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: #1a1a1a;
            overflow: hidden;
        }

        .slide-container {
            width: 100vw;
            height: 100vh;
            display: flex;
            scroll-snap-type: x mandatory;
            overflow-x: scroll;
            scroll-behavior: smooth;
        }

        .slide {
            min-width: 100vw;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            padding: 60px;
            scroll-snap-align: start;
            position: relative;
        }

        .slide:nth-child(1) {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        .slide:nth-child(2) {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            color: white;
        }

        .slide:nth-child(3) {
            background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
            color: white;
        }

        .slide:nth-child(4) {
            background: linear-gradient(135deg, #43e97b 0%, #38f9d7 100%);
            color: white;
        }

        .slide h1 {
            font-size: 4em;
            margin-bottom: 20px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .slide h2 {
            font-size: 3em;
            margin-bottom: 30px;
        }

        .slide p {
            font-size: 1.5em;
            max-width: 800px;
            text-align: center;
            line-height: 1.6;
        }

        .controls {
            position: fixed;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 100;
            display: flex;
            gap: 20px;
            background: rgba(0,0,0,0.5);
            padding: 20px 30px;
            border-radius: 50px;
        }

        button {
            background: white;
            border: none;
            padding: 12px 24px;
            font-size: 1em;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.3s;
        }

        button:hover {
            background: #f0f0f0;
            transform: scale(1.05);
        }

        .slide-counter {
            color: white;
            font-size: 1.1em;
            display: flex;
            align-items: center;
            padding: 0 20px;
        }
    </style>
</head>
<body>
    <div class="slide-container" id="slideContainer">
        <div class="slide">
            <h1>William Lynch</h1>
            <p>Portfolio June 2026</p>
        </div>
        
        <div class="slide">
            <h2>Project 3</h2>
            <p>An innovative project showcasing [your work]</p>
        </div>
        
        <div class="slide">
            <h2>Overview</h2>
            <p>Comprehensive overview of your project</p>
        </div>
        
        <div class="slide">
            <h2>Results & Impact</h2>
            <p>Key findings and conclusions</p>
        </div>
    </div>

    <div class="controls">
        <button onclick="previousSlide()">← Previous</button>
        <span class="slide-counter"><span id="current">1</span> / <span id="total">4</span></span>
        <button onclick="nextSlide()">Next →</button>
    </div>

    <script>
        const container = document.getElementById('slideContainer');
        const slides = document.querySelectorAll('.slide');
        let currentSlide = 0;

        function updateCounter() {
            document.getElementById('current').textContent = currentSlide + 1;
            document.getElementById('total').textContent = slides.length;
        }

        function nextSlide() {
            if (currentSlide < slides.length - 1) {
                currentSlide++;
                slides[currentSlide].scrollIntoView({ behavior: 'smooth' });
                updateCounter();
            }
        }

        function previousSlide() {
            if (currentSlide > 0) {
                currentSlide--;
                slides[currentSlide].scrollIntoView({ behavior: 'smooth' });
                updateCounter();
            }
        }

        // Keyboard navigation
        document.addEventListener('keydown', (e) => {
            if (e.key === 'ArrowRight') nextSlide();
            if (e.key === 'ArrowLeft') previousSlide();
        });

        updateCounter();
    </script>
</body>
</html>
# Project 3: [Project 

## Overview
[Provide a comprehensive overview of your project here]

## Background & Motivation
[Explain what problem you were trying to solve or what question you were investigating]

## Methodology

### Materials
- [Material specifications and sources]

### Experimental Methods
- [Techniques and equipment used]
- [Procedures followed]

### Analysis Techniques
- [Data analysis methods]
- [Characterization techniques]

## Results

### Key Findings
[Present your main findings here]

### Data & Visualizations
[Insert plots, graphs, images, or links to data]

### Discussion
[Interpret your results and explain their significance]

## Conclusions

[Summarize the key takeaways and implications of your work]

## Future Work

[Discuss potential next steps or improvements]

## References

[List relevant publications, standards, or resources]

---

*Project Duration: [Dates]*  
*Status: [Completed/Ongoing]*
