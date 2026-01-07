<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Professional Receipt - Basic Engineering</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/dom-to-image/2.6.0/dom-to-image.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <link href="https://fonts.googleapis.com/css2?family=Kantumruy+Pro:wght@400;700&display=swap" rel="stylesheet">
    <style>
        body { font-family: 'Kantumruy Pro', sans-serif; background-color: #f1f5f9; }
        .receipt-container { 
            width: 380px; 
            background: white; 
            margin: 0 auto; 
            position: relative;
            padding-bottom: 20px;
        }
        .notch-bottom {
            background-image: radial-gradient(circle at 10px -5px, transparent 12px, white 13px);
            background-size: 20px 20px;
            height: 15px; width: 100%;
            position: absolute; bottom: 0; left: 0;
        }
        .logo-box {
            width: 85px;
            height: 85px;
            margin: 0 auto 12px auto;
            background: white;
            border-radius: 50%;
            padding: 2px;
            border: 3px solid #fbbf24;
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }
        #logo-preview {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }
        @media print { .no-print { display: none; } }
    </style>
</head>
<body class="p-4">

    <!-- Control Panel -->
    <div class="w-full max-w-[380px] mx-auto bg-white p-5 rounded-2xl shadow-xl mb-6 no-print border-b-4 border-blue-600">
        <h2 class="text-lg font-bold text-blue-900 mb-4 text-center tracking-tight">រៀបចំវិក្កយបត្រ</h2>
        
        <div class="space-y-4">
            <!-- Upload Logo Section -->
            <div class="flex flex-col items-center p-3 border-2 border-dashed border-slate-200 rounded-xl bg-slate-50">
                <p class="text-[10px] font-bold text-slate-500 uppercase mb-2">សូមជ្រើសរើសរូបភាព Logo</p>
                <input type="file" id="logo-input" accept="image/*" class="text-xs text-slate-500 file:mr-4 file:py-2 file:px-4 file:rounded-full file:border-0 file:text-xs file:font-semibold file:bg-blue-50 file:text-blue-700 hover:file:bg-blue-100" onchange="handleLogoUpload(event)">
            </div>

            <input type="text" id="in_name" placeholder="ឈ្មោះសិស្ស" class="w-full p-2.5 border rounded-xl outline-none focus:ring-2 focus:ring-blue-500" oninput="sync()">
            
            <div class="grid grid-cols-2 gap-2">
                <input type="text" id="in_id" placeholder="អត្តលេខ" class="p-2.5 border rounded-xl outline-none" oninput="sync()">
                <input type="text" id="in_shift" placeholder="វេនសិក្សា" class="p-2.5 border rounded-xl outline-none" oninput="sync()">
            </div>

            <!-- Dynamic Items Container -->
            <div class="bg-slate-50 p-3 rounded-xl border border-slate-100">
                <div id="items-container" class="space-y-3">
                    <!-- Items will be injected here via JS -->
                </div>
                <button onclick="addItem()" class="mt-3 w-full py-2 border-2 border-dashed border-blue-200 text-blue-500 rounded-lg text-sm font-bold hover:bg-blue-50 transition-colors">
                    + បន្ថែមវគ្គសិក្សា
                </button>
            </div>

            <div class="flex items-center gap-2">
                <span class="text-xs font-bold text-red-500 shrink-0">បញ្ចុះតម្លៃ ($)</span>
                <input type="number" id="in_discount" value="0" class="w-full p-2 border rounded-xl text-right font-bold text-red-600 border-red-100" oninput="sync()">
            </div>
        </div>
        
        <button id="downloadBtn" onclick="saveAsPDF()" class="w-full mt-5 bg-blue-900 text-white font-bold py-4 rounded-xl shadow-lg flex items-center justify-center gap-2 active:scale-95 transition-all">
            ទាញយកជា PDF
        </button>
    </div>

    <!-- Receipt Area -->
    <div id="receipt-area" class="receipt-container shadow-2xl rounded-t-3xl overflow-hidden">
        
        <!-- Header -->
        <div class="bg-blue-900 p-8 text-center text-white">
            <div class="logo-box" id="logo-box">
                <!-- លោហ្គោនឹងបង្ហាញនៅទីនេះ -->
                <img id="logo-preview" src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' fill='none' viewBox='0 0 24 24' stroke='%23cbd5e1'%3E%3Cpath stroke-linecap='round' stroke-linejoin='round' stroke-width='2' d='M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z' /%3E%3C/svg%3E" alt="Logo">
            </div>
            <h1 class="text-xl font-bold tracking-tight uppercase">Basic Engineering</h1>
            <p class="text-blue-300 text-[9px] uppercase tracking-[0.3em] font-medium">Technical Training Center</p>
        </div>

        <div class="bg-blue-800 px-6 py-3 text-white flex justify-between items-center text-[10px] font-bold border-t border-blue-700">
            <span>#BE-២០២៦-០០១</span>
            <span>០៧ មករា ២០២៦</span>
        </div>

        <div class="p-7 space-y-6">
            <div class="border-b border-dashed border-slate-200 pb-5">
                <p class="text-[9px] text-slate-400 font-bold uppercase tracking-widest mb-1">ព័ត៌មានសិស្ស / Student</p>
                <p class="text-xl font-bold text-slate-800 leading-tight" id="out_name">---</p>
                <div class="flex justify-between mt-2 text-xs text-slate-500 font-bold">
                    <span id="out_id">អត្តលេខ៖ ---</span>
                    <span id="out_shift" class="text-blue-700">វេន៖ ---</span>
                </div>
            </div>

            <!-- Dynamic Output List -->
            <div id="receipt-items-list" class="space-y-4">
                <!-- Output items will be here -->
            </div>

            <div class="mt-8 bg-slate-50 p-5 rounded-2xl border border-slate-100 space-y-2">
                <div class="flex justify-between text-xs text-slate-500 font-bold">
                    <span>សរុបរង (Subtotal)</span>
                    <span id="out_subtotal">$0.00</span>
                </div>
                <div class="flex justify-between text-xs text-red-500 font-bold">
                    <span>បញ្ចុះតម្លៃ (Discount)</span>
                    <span id="out_discount">-$0.00</span>
                </div>
                <div class="flex justify-between items-center pt-3 border-t border-slate-200">
                    <span class="font-bold text-slate-800">សរុប (Total)</span>
                    <span class="text-2xl font-black text-blue-900" id="out_total">$0.00</span>
                </div>
            </div>

            <div class="py-4 flex justify-center">
                <div class="border-4 border-emerald-500/20 text-emerald-500 px-5 py-1.5 rounded-xl font-black text-xl rotate-[-4deg] uppercase tracking-tighter">
                    PAID / បង់រួច
                </div>
            </div>

            <!-- Signatures Section -->
            <div class="flex justify-between items-end px-2 mt-4 pb-2">
                <div class="text-center">
                    <div class="h-10 w-24 border-b border-slate-300 mx-auto mb-1"></div>
                    <p class="text-[9px] font-bold text-slate-400">ហត្ថលេខាសិស្ស</p>
                </div>
                <div class="text-center">
                    <div class="h-10 w-24 border-b border-slate-300 mx-auto mb-1"></div>
                    <p class="text-[9px] font-bold text-slate-400">ហត្ថលេខាគ្រូ</p>
                </div>
            </div>

            <div class="text-center pt-4 border-t border-slate-50">
                <p class="text-sm font-black text-blue-900">០៨៨ ៧៥៤ ៤១៥៣</p>
                <p class="text-[9px] text-slate-400 mt-1 uppercase tracking-widest">Siem Reap, Cambodia</p>
            </div>
        </div>
        
        <div class="notch-bottom"></div>
    </div>

    <div class="h-20 no-print"></div>

    <script>
        // Initial Data
        const initialItems = [
            { name: "វគ្គសិក្សា AutoCAD", price: 100 },
            { name: "វគ្គសិក្សា SketchUp", price: 80 }
        ];

        function handleLogoUpload(event) {
            const reader = new FileReader();
            reader.onload = function() {
                const output = document.getElementById('logo-preview');
                output.src = reader.result;
            };
            reader.readAsDataURL(event.target.files[0]);
        }

        // --- Dynamic Item Management ---

        function createItemRow(name = '', price = 0) {
            const div = document.createElement('div');
            div.className = 'flex gap-2 item-row';
            div.innerHTML = `
                <input type="text" placeholder="ឈ្មោះវគ្គសិក្សា" value="${name}" class="item-name flex-1 p-2 border rounded-lg text-sm" oninput="sync()">
                <input type="number" placeholder="$" value="${price}" class="item-price w-16 p-2 border rounded-lg text-right font-bold text-blue-600" oninput="sync()">
                <button onclick="removeItem(this)" class="px-2 text-red-400 hover:text-red-600 hover:bg-red-50 rounded">
                    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="2" stroke="currentColor" class="w-4 h-4">
                        <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                    </svg>
                </button>
            `;
            return div;
        }

        function addItem() {
            const container = document.getElementById('items-container');
            container.appendChild(createItemRow());
            sync();
        }

        function removeItem(btn) {
            const row = btn.closest('.item-row');
            const container = document.getElementById('items-container');
            // Prevent removing the last row if you want at least one (optional)
            // if (container.children.length <= 1) return; 
            row.remove();
            sync();
        }

        function initItems() {
            const container = document.getElementById('items-container');
            container.innerHTML = '';
            initialItems.forEach(item => {
                container.appendChild(createItemRow(item.name, item.price));
            });
            sync();
        }

        // --- Sync Function ---

        function sync() {
            // Header Info
            const name = document.getElementById('in_name').value || '---';
            const id = document.getElementById('in_id').value || '---';
            const shift = document.getElementById('in_shift').value || '---';
            
            document.getElementById('out_name').innerText = name;
            document.getElementById('out_id').innerText = 'អត្តលេខ៖ ' + id;
            document.getElementById('out_shift').innerText = 'វេន៖ ' + shift;

            // Items Processing
            const itemRows = document.querySelectorAll('.item-row');
            const receiptList = document.getElementById('receipt-items-list');
            receiptList.innerHTML = ''; // Clear current receipt list

            let subtotal = 0;

            itemRows.forEach(row => {
                const nameVal = row.querySelector('.item-name').value;
                const priceVal = parseFloat(row.querySelector('.item-price').value) || 0;
                
                if (nameVal || priceVal > 0) { // Only show if not completely empty
                    subtotal += priceVal;

                    // Create receipt row HTML
                    const receiptRow = document.createElement('div');
                    receiptRow.className = 'flex justify-between items-start';
                    receiptRow.innerHTML = `
                        <span class="text-sm font-bold text-slate-700 w-2/3 leading-relaxed">${nameVal}</span>
                        <span class="font-bold text-slate-800">$${priceVal.toFixed(2)}</span>
                    `;
                    receiptList.appendChild(receiptRow);
                }
            });

            // Totals
            const discount = parseFloat(document.getElementById('in_discount').value) || 0;
            const total = Math.max(0, subtotal - discount);
            
            document.getElementById('out_subtotal').innerText = '$' + subtotal.toFixed(2);
            document.getElementById('out_discount').innerText = '-$' + discount.toFixed(2);
            document.getElementById('out_total').innerText = '$' + total.toFixed(2);
        }

        async function saveAsPDF() {
            const node = document.getElementById('receipt-area');
            const btn = document.getElementById('downloadBtn');
            const studentName = document.getElementById('in_name').value || 'Customer';
            const { jsPDF } = window.jspdf;

            btn.disabled = true;
            btn.innerText = 'កំពុងរក្សាទុក...';

            try {
                const dataUrl = await domtoimage.toPng(node, {
                    width: node.offsetWidth,
                    height: node.offsetHeight,
                    quality: 1
                });

                const imgWidth = 80;
                const imgHeight = (node.offsetHeight * imgWidth) / node.offsetWidth;
                
                const pdf = new jsPDF({
                    orientation: 'p',
                    unit: 'mm',
                    format: [imgWidth, imgHeight]
                });

                pdf.addImage(dataUrl, 'PNG', 0, 0, imgWidth, imgHeight);
                pdf.save(`BE_Receipt_${studentName}.pdf`);
                
            } catch (error) {
                console.error('PDF Error:', error);
                alert('មានបញ្ហាក្នុងការបង្កើត PDF');
            } finally {
                btn.disabled = false;
                btn.innerText = 'ទាញយកជា PDF';
            }
        }
        
        // Initialize on load
        window.onload = initItems;
    </script>
</body>
</html>
