<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Aqua Works Detailing | Instant Quote</title>
    <!-- Load Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f4f7f9;
        }
        .card {
            box-shadow: 0 10px 30px rgba(0, 50, 100, 0.1);
            border: 1px solid #e2e8f0;
        }
        .aqua-gradient {
            background: linear-gradient(90deg, #10b981 0%, #06b6d4 100%); /* Emerald to Cyan */
        }
        .focus-ring {
            transition: all 0.2s;
        }
        .focus-ring:focus {
            box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.5); /* Emerald focus ring */
        }
    </style>
</head>
<body class="p-4 md:p-8 min-h-screen">

    <div id="app" class="max-w-4xl mx-auto">

        <!-- Header -->
        <header class="text-center mb-8 p-4 rounded-xl aqua-gradient text-white card">
            <h1 class="text-3xl font-bold">Aqua Works Detailing</h1>
            <p class="text-lg font-medium">Instant Mobile Service Quote</p>
        </header>

        <!-- Main Quote Calculator Grid -->
        <div class="grid grid-cols-1 lg:col-span-3 gap-6">

            <!-- Inputs Column (Col 1 & 2 on desktop) -->
            <div class="lg:col-span-2 space-y-6">

                <!-- Vehicle Size Selector -->
                <div class="bg-white p-6 rounded-xl card focus-ring">
                    <h2 class="text-xl font-semibold text-gray-800 mb-4 flex items-center">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2 text-teal-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 10h18M3 14h18m-9-4v8m-7-8h14a2 2 0 012 2v4a2 2 0 01-2 2H5a2 2 0 01-2-2v-4a2 2 0 012-2z" />
                        </svg>
                        1. Select Vehicle Size
                    </h2>
                    <select id="vehicleSize" onchange="calculateQuote()" class="w-full p-3 border border-gray-300 rounded-lg focus-ring text-gray-700">
                        <option value="S">Size S: Sedan & Hatchback</option>
                        <option value="M">Size M: Crossover, Small SUV</option>
                        <option value="L">Size L: SUV, Bakkie, Large Van</option>
                    </select>
                </div>

                <!-- Service Package Selector -->
                <div class="bg-white p-6 rounded-xl card focus-ring">
                    <h2 class="text-xl font-semibold text-gray-800 mb-4 flex items-center">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2 text-teal-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8h12a2 2 0 002-2v-4a2 2 0 00-2-2H6a2 2 0 00-2 2v4a2 2 0 002 2z" />
                        </svg>
                        2. Choose Your Service Package
                    </h2>
                    <div class="space-y-3">
                        <label class="flex items-center p-3 bg-gray-50 rounded-lg cursor-pointer hover:bg-teal-50 transition duration-150">
                            <input type="radio" name="package" value="A_EXPRESS" onclick="calculateQuote()" class="form-radio h-4 w-4 text-teal-600 border-gray-300 focus:ring-teal-500" checked>
                            <span class="ml-3 text-gray-700 font-medium">Aqua Express Exterior (Exterior Wash)</span>
                        </label>
                        <label class="flex items-center p-3 bg-gray-50 rounded-lg cursor-pointer hover:bg-teal-50 transition duration-150">
                            <input type="radio" name="package" value="B_INTERIOR" onclick="calculateQuote()" class="form-radio h-4 w-4 text-teal-600 border-gray-300 focus:ring-teal-500">
                            <span class="ml-3 text-gray-700 font-medium">Aqua Interior Renewal (Interior Clean)</span>
                        </label>
                         <label class="flex items-center p-3 bg-gray-50 rounded-lg cursor-pointer hover:bg-teal-50 transition duration-150">
                            <input type="radio" name="package" value="C_RESET" onclick="calculateQuote()" class="form-radio h-4 w-4 text-teal-600 border-gray-300 focus:ring-teal-500">
                            <span class="ml-3 text-gray-700 font-medium">The Full Car Reset Special (Express + Renewal)</span>
                        </label>
                        <label class="flex items-center p-3 bg-teal-50 rounded-lg cursor-pointer border border-teal-200 transition duration-150">
                            <input type="radio" name="package" value="D_CERAMIC" onclick="calculateQuote()" class="form-radio h-4 w-4 text-teal-600 border-gray-300 focus:ring-teal-500">
                            <span class="ml-3 text-gray-700 font-medium">The 6-Month Ceramic Protection (Ultimate)</span>
                        </label>
                    </div>
                </div>

                <!-- Add-Ons Selector -->
                <div class="bg-white p-6 rounded-xl card focus-ring">
                    <h2 class="text-xl font-semibold text-gray-800 mb-4 flex items-center">
                        <svg xmlns="http://www.w3.org/2000/svg" class="h-6 w-6 mr-2 text-teal-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v3m0 0v3m0-3h3m-3 0H9m12 0a9 9 0 11-18 0 9 9 0 0118 0z" />
                        </svg>
                        3. Optional Add-Ons
                    </h2>
                    <div class="space-y-2">
                        <label class="flex items-center">
                            <input type="checkbox" id="addon_hair" value="375" onclick="calculateQuote()" class="form-checkbox h-4 w-4 text-teal-600 rounded">
                            <span class="ml-3 text-gray-700">Pet Hair Removal (R250 - R500, est. R375)</span>
                        </label>
                        <!-- Price is R500 -->
                        <label class="flex items-center">
                            <input type="checkbox" id="addon_ebd" value="500" onclick="calculateQuote()" class="form-checkbox h-4 w-4 text-teal-600 rounded">
                            <span class="ml-3 text-gray-700">Engine Bay Detailing (EBD) (R500)</span>
                        </label>
                        <label class="flex items-center">
                            <input type="checkbox" id="addon_stain" value="300" onclick="calculateQuote()" class="form-checkbox h-4 w-4 text-teal-600 rounded">
                            <span class="ml-3 text-gray-700">Deep Stain Extraction (Per Section) (R300)</span>
                        </label>
                        <label class="flex items-center">
                            <input type="checkbox" id="addon_light" value="450" onclick="calculateQuote()" class="form-checkbox h-4 w-4 text-teal-600 rounded">
                            <span class="ml-3 text-gray-700">Headlight Restoration (R450)</span>
                        </label>
                    </div>
                    <p class="text-sm text-red-500 mt-2">*Note: Prices are minimum estimates. Final price confirmed on-site.</p>
                </div>
            </div>

            <!-- Summary Column (Col 3 on desktop) -->
            <div class="lg:col-span-1">
                <div class="sticky top-4 bg-white p-6 rounded-xl card shadow-xl border-teal-400 border-2">
                    <h2 class="text-2xl font-bold text-teal-600 mb-4">Your Quote Summary</h2>

                    <!-- Price Breakdowns -->
                    <div class="space-y-2 mb-4 text-gray-700">
                        <div class="flex justify-between">
                            <span>Base Service Price:</span>
                            <span id="basePrice" class="font-semibold">R0.00</span>
                        </div>
                        <div class="flex justify-between">
                            <span>Add-Ons Total:</span>
                            <span id="addonsTotal" class="font-semibold">R0.00</span>
                        </div>
                        <div class="border-t border-gray-200 pt-2 flex justify-between text-xl font-bold text-gray-900">
                            <span>ESTIMATED TOTAL:</span>
                            <span id="estimatedTotal" class="text-teal-600">R0.00</span>
                        </div>
                    </div>

                    <!-- Deposit and Balance -->
                    <div class="bg-teal-50 p-4 rounded-lg space-y-2 border border-teal-200">
                        <h3 class="font-bold text-lg text-teal-700">Booking Requirements</h3>
                        <div class="flex justify-between font-semibold text-gray-800">
                            <span>50% Deposit Required:</span>
                            <span id="depositRequired" class="text-teal-800">R0.00</span>
                        </div>
                        <p class="text-sm text-teal-600">This deposit secures your appointment and is non-refundable.</p>
                        <div class="flex justify-between font-semibold text-gray-800 border-t border-teal-300 pt-2 mt-2">
                            <span>BALANCE DUE (On Completion):</span>
                            <span id="balanceDue" class="text-xl text-teal-900">R0.00</span>
                        </div>
                    </div>

                    <!-- Booking Button -->
                    <!-- The href will be set dynamically by JavaScript to the WhatsApp link -->
                    <a id="bookingLink" href="#" target="_blank" class="mt-6 w-full inline-block text-center py-3 rounded-xl text-white font-bold tracking-wider aqua-gradient hover:opacity-90 transition duration-150">
                        BOOK NOW (Contact Aqua Works Detailing)
                    </a>
                    <p class="text-xs text-center text-gray-500 mt-2">Prices in Rand (R)</p>
                </div>
            </div>
        </div>
    </div>

    <script>
        // --- IMPORTANT: REPLACE WITH YOUR WHATSAPP NUMBER AND COUNTRY CODE (e.g., 27721234567) ---
        const WHATSAPP_NUMBER = '27798498335'; 
        // ------------------------------------------------------------------------------------------

        // Prices based on your finalized Service and Pricing Guide
        const PRICES = {
            // Packages: [S, M, L]
            "A_EXPRESS": [550, 650, 750],   // Aqua Express Exterior
            "B_INTERIOR": [600, 700, 800],  // Aqua Interior Renewal
            // Full Car Reset is Express + Interior
            "C_RESET": [550 + 600, 650 + 700, 750 + 800], // R1150, R1350, R1550
            "D_CERAMIC": [2950, 3450, 3750] // 6-Month Ceramic Protection
        };

        const SIZE_INDEX = {
            "S": 0, // Sedan & Hatchback
            "M": 1, // Crossover
            "L": 2  // SUV & Bakkie
        };

        function calculateQuote() {
            // 1. Get Selections
            const sizeElement = document.getElementById('vehicleSize');
            const size = sizeElement.value;
            const packageElement = document.querySelector('input[name="package"]:checked');
            
            if (!packageElement) {
                 updateDisplay(0, 0, 0, 0, 0);
                 return;
            }
            const packageKey = packageElement.value;

            // 2. Calculate Base Price
            const sizeIndex = SIZE_INDEX[size];
            const basePrice = PRICES[packageKey] ? PRICES[packageKey][sizeIndex] : 0;
            
            // 3. Calculate Add-Ons Total and build Add-Ons list for the WhatsApp message
            let addonsTotal = 0;
            let addonsNames = [];
            const addons = document.querySelectorAll('input[type="checkbox"][id^="addon_"]:checked');
            addons.forEach(addon => {
                // Parse the value of the checkbox (which holds the price)
                addonsTotal += parseFloat(addon.value);
                // Extract only the name (e.g., "Pet Hair Removal") by removing the price in parentheses
                const name = addon.parentNode.querySelector('span').textContent.replace(/\s*\(.*\)/, '').trim();
                addonsNames.push(name);
            });

            // 4. Calculate Final Totals
            const estimatedTotal = basePrice + addonsTotal;
            const depositRequired = estimatedTotal / 2;
            const balanceDue = estimatedTotal - depositRequired;

            // 5. Construct the WhatsApp Message
            const sizeText = sizeElement.options[sizeElement.selectedIndex].text.replace(/\s*\(.*\)/, '').trim();
            const packageText = packageElement.parentNode.querySelector('span').textContent.replace(/\s*\(.*\)/, '').trim();
            const addonsList = addonsNames.length > 0 ? addonsNames.join(', ') : 'None';

            const message = `Hello Aqua Works Detailing! I'd like to book a mobile detailing service. My estimated total quote is R${estimatedTotal.toFixed(2)}.

My selections are:
- Vehicle Size: ${sizeText}
- Package: ${packageText}
- Add-Ons: ${addonsList}

Please confirm availability and the final price!`;

            const encodedMessage = encodeURIComponent(message);
            const whatsappLink = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodedMessage}`;


            // 6. Update the Display and Link
            updateDisplay(basePrice, addonsTotal, estimatedTotal, depositRequired, balanceDue);
            document.getElementById('bookingLink').href = whatsappLink;
        }

        function updateDisplay(base, addons, total, deposit, balance) {
            const formatRands = (amount) => {
                // Simple formatting for South African Rand (R)
                return 'R' + amount.toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, " ");
            };

            document.getElementById('basePrice').textContent = formatRands(base);
            document.getElementById('addonsTotal').textContent = formatRands(addons);
            document.getElementById('estimatedTotal').textContent = formatRands(total);
            document.getElementById('depositRequired').textContent = formatRands(deposit);
            document.getElementById('balanceDue').textContent = formatRands(balance);
        }

        // Initialize the calculator and set the link on load
        window.onload = calculateQuote;
    </script>
</body>
</html>
