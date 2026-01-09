<!DOCTYPE html>
<html lang="bn">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>কোচিং সেন্টার - ব্যাচ ২০২৬</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        /* পূর্বের CSS একই রাখুন, শুধু share section এ পরিবর্তন */
        
        /* Share Section Styles */
        .share-options {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-top: 20px;
        }
        
        .share-option-btn {
            padding: 15px;
            background: #f8f9fa;
            border: 2px solid #dee2e6;
            border-radius: 10px;
            font-size: 16px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
            transition: all 0.3s;
        }
        
        .share-option-btn:hover {
            background: #e9ecef;
            border-color: #3498db;
            transform: translateY(-3px);
        }
        
        .share-option-btn.whatsapp {
            background: linear-gradient(135deg, #25D366 0%, #128C7E 100%);
            color: white;
            border-color: #25D366;
        }
        
        .share-option-btn.link {
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            color: white;
            border-color: #3498db;
        }
        
        .share-option-btn.export {
            background: linear-gradient(135deg, #9b59b6 0%, #8e44ad 100%);
            color: white;
            border-color: #9b59b6;
        }
        
        /* Mobile responsive */
        @media (max-width: 768px) {
            .share-btn {
                bottom: 100px;
                left: 20px;
            }
            
            .login-btn {
                bottom: 100px;
                right: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- পূর্বের HTML একই রাখুন -->
    
    <script>
        // Open Share Panel - এখানে শুধু কোড পরিবর্তন করেছি
        function openSharePanel() {
            elements.adminPanelTitle.textContent = 'শেয়ার করুন';
            
            // Create a simple share message WITHOUT file:// link
            const shareMessage = `📚 *${appData.coachingName} - ব্যাচ ২০২৬* 📚\n\n` +
                                `👨‍🏫 *স্যার:* ${appData.teacherName}\n` +
                                `📝 *পদবী:* ${appData.teacherTitle}\n\n` +
                                `ℹ️ *ব্যাচ সম্পর্কে:*\n${appData.batchDescription}\n\n` +
                                `👥 *মোট শিক্ষার্থী:* ${appData.students.length} জন\n\n` +
                                `📋 *শিক্ষার্থীদের তালিকা:*\n`;
            
            // Add students list to the message (only first 5 to keep it short)
            appData.students.slice(0, 5).forEach((student, index) => {
                shareMessage += `${index + 1}. ${student.name}\n`;
            });
            
            if (appData.students.length > 5) {
                shareMessage += `... এবং আরও ${appData.students.length - 5} জন\n`;
            }
            
            shareMessage += `\n💡 *নোট:* এই তথ্যটি শুধুমাত্র আমাদের ব্যাচের জন্য তৈরি করা হয়েছে।`;
            
            elements.adminFormContent.innerHTML = `
                <div class="form-group">
                    <p>এই কোচিং সেন্টারের তথ্য অন্যদের সাথে শেয়ার করুন:</p>
                    <div class="share-options">
                        <button class="share-option-btn whatsapp" id="shareWhatsApp">
                            <i class="fab fa-whatsapp"></i>
                            হোয়াটসঅ্যাপে শেয়ার করুন
                        </button>
                        <button class="share-option-btn link" id="copyText">
                            <i class="fas fa-copy"></i>
                            তথ্য কপি করুন
                        </button>
                        <button class="share-option-btn export" id="exportData">
                            <i class="fas fa-download"></i>
                            ডাটা এক্সপোর্ট করুন
                        </button>
                    </div>
                    <p style="margin-top: 15px; font-size: 14px; color: #666;">
                        <i class="fas fa-info-circle"></i> এই ফাইলটি আপনার ডিভাইসে আছে, তাই লিংক শেয়ার করা যাবে না। 
                        তথ্য কপি করে শেয়ার করুন অথবা ফাইলটি অন্যকে পাঠিয়ে দিন।
                    </p>
                </div>
                <div class="form-actions">
                    <button class="btn btn-secondary" id="cancelShare">বাতিল</button>
                </div>
            `;
            
            elements.adminPanel.classList.add('active');
            
            // Add event listeners
            document.getElementById('shareWhatsApp').addEventListener('click', function() {
                shareTextOnWhatsApp(shareMessage);
            });
            
            document.getElementById('copyText').addEventListener('click', function() {
                copyTextToClipboard(shareMessage);
            });
            
            document.getElementById('exportData').addEventListener('click', function() {
                exportDataAsFile();
            });
            
            document.getElementById('cancelShare').addEventListener('click', closeAdminPanel);
        }

        // Share text on WhatsApp (without file link)
        function shareTextOnWhatsApp(text) {
            try {
                // For mobile devices - use a simpler approach
                const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
                
                if (isMobile) {
                    // For mobile, use WhatsApp API with ONLY text (no special characters)
                    const cleanText = text.replace(/\*/g, '').replace(/\n/g, '%0a');
                    const whatsappUrl = `https://api.whatsapp.com/send?text=${cleanText}`;
                    
                    // Try to open WhatsApp
                    window.open(whatsappUrl, '_blank');
                    
                    setTimeout(() => {
                        alert('হোয়াটসঅ্যাপ ওপেন হচ্ছে...\nযদি না ওপেন হয়, তাহলে তথ্যটি কপি করে ম্যানুয়ালি শেয়ার করুন।');
                    }, 500);
                } else {
                    // For desktop, show the text for manual copy
                    alert('ডেস্কটপে হোয়াটসঅ্যাপ শেয়ার করতে:\n\n' +
                          '1. নিচের তথ্যটি কপি করুন\n' +
                          '2. https://web.whatsapp.com ওপেন করুন\n' +
                          '3. কপি করা তথ্যটি পেস্ট করুন\n\n' +
                          'তথ্য:\n' + text);
                }
            } catch (error) {
                // Fallback: Show message for manual copy
                showShareTextModal(text);
            }
            
            closeAdminPanel();
        }

        // Copy text to clipboard
        function copyTextToClipboard(text) {
            if (navigator.clipboard && window.isSecureContext) {
                navigator.clipboard.writeText(text)
                    .then(() => {
                        alert('তথ্য কপি করা হয়েছে!\n\nএখন আপনি এটি হোয়াটসঅ্যাপ, মেসেঞ্জার বা অন্য কোনো অ্যাপে পেস্ট করে শেয়ার করতে পারেন।');
                    })
                    .catch(() => {
                        fallbackCopyText(text);
                    });
            } else {
                fallbackCopyText(text);
            }
            
            function fallbackCopyText(text) {
                const textArea = document.createElement('textarea');
                textArea.value = text;
                document.body.appendChild(textArea);
                textArea.select();
                
                try {
                    document.execCommand('copy');
                    alert('তথ্য কপি করা হয়েছে!\n\nএখন আপনি এটি হোয়াটসঅ্যাপ, মেসেঞ্জার বা অন্য কোনো অ্যাপে পেস্ট করে শেয়ার করতে পারেন।');
                } catch (err) {
                    showShareTextModal(text);
                }
                
                document.body.removeChild(textArea);
            }
            
            closeAdminPanel();
        }

        // Show text in a modal for manual copy
        function showShareTextModal(text) {
            const modalHtml = `
                <div style="position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.8); z-index:2000; display:flex; align-items:center; justify-content:center;">
                    <div style="background:white; border-radius:15px; padding:25px; width:90%; max-width:500px; max-height:80vh; overflow-y:auto;">
                        <h3 style="color:#2c3e50; margin-bottom:15px; text-align:center;">শেয়ার করার তথ্য</h3>
                        <div style="background:#f8f9fa; padding:15px; border-radius:10px; margin-bottom:20px; max-height:300px; overflow-y:auto; font-size:14px; white-space:pre-wrap;">
                            ${text.replace(/\n/g, '<br>')}
                        </div>
                        <p style="margin-bottom:15px; color:#666; font-size:14px;">
                            উপরের তথ্যটি সিলেক্ট করে কপি করুন (Ctrl+A তারপর Ctrl+C) এবং হোয়াটসঅ্যাপ বা অন্য কোনো অ্যাপে পেস্ট করুন।
                        </p>
                        <button onclick="this.parentElement.parentElement.remove()" style="width:100%; padding:12px; background:#3498db; color:white; border:none; border-radius:8px; font-size:16px; cursor:pointer;">
                            ঠিক আছে
                        </button>
                    </div>
                </div>
            `;
            
            const modalDiv = document.createElement('div');
            modalDiv.innerHTML = modalHtml;
            document.body.appendChild(modalDiv);
            
            // Auto-select the text
            setTimeout(() => {
                const textDiv = modalDiv.querySelector('div[style*="background:#f8f9fa"]');
                if (textDiv) {
                    const range = document.createRange();
                    range.selectNodeContents(textDiv);
                    const selection = window.getSelection();
                    selection.removeAllRanges();
                    selection.addRange(range);
                }
            }, 100);
        }

        // Export data as a downloadable file
        function exportDataAsFile() {
            const dataStr = JSON.stringify(appData, null, 2);
            const dataBlob = new Blob([dataStr], { type: 'application/json' });
            
            // Create download link
            const downloadLink = document.createElement('a');
            downloadLink.href = URL.createObjectURL(dataBlob);
            downloadLink.download = `coaching_batch_2026_${new Date().toISOString().split('T')[0]}.json`;
            
            // Trigger download
            document.body.appendChild(downloadLink);
            downloadLink.click();
            document.body.removeChild(downloadLink);
            
            alert('ডাটা ফাইল ডাউনলোড হয়েছে! এই ফাইলটি অন্যকে পাঠিয়ে দিতে পারেন।\n\nফাইলটি অন্য ডিভাইসে ওপেন করলে সব তথ্য দেখা যাবে।');
            closeAdminPanel();
        }

        // Rest of your JavaScript code remains the same...
    </script>
</body>
</html>
