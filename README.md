<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Life Meter</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: transparent;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 500px;
        }

        .title {
            color: #333;
            text-align: center;
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 20px;
        }

        .progress-bar {
            width: 100%;
            height: 32px;
            background: #f0f0f0;
            border-radius: 16px;
            overflow: hidden;
            position: relative;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #4ade80 0%, #22c55e 100%);
            transition: width 0.5s ease;
            border-radius: 16px;
        }

        .percentage {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: #000;
            font-size: 13px;
            font-weight: 600;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="title">Life Remaining</div>
        <div class="progress-bar">
            <div class="progress-fill" id="progress"></div>
            <div class="percentage" id="percentage">100%</div>
        </div>
    </div>

    <script>
        const startDate = new Date('1989-02-13');
        const endDate = new Date('2074-02-13');

        function updateMeter() {
            const now = new Date();
            const totalTime = endDate - startDate;
            const remaining = endDate - now;
            const percentage = Math.max(0, Math.min(100, (remaining / totalTime) * 100));

            const progressBar = document.getElementById('progress');
            progressBar.style.width = percentage + '%';

            document.getElementById('percentage').textContent = percentage.toFixed(1) + '%';
        }

        updateMeter();
        setInterval(updateMeter, 1000);
    </script>
</body>
</html>
