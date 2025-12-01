<html lang="th">
<head>
    <meta charset="UTF-8">
    <title>Good Student Stars - Demo</title>
    <style>
        /* Base Styles */
        body { font-family: Tahoma, sans-serif; background: #f4f6fa; margin: 0; padding: 0; }
        .container { max-width: 800px; margin: 32px auto; background: #fff; border-radius: 10px; box-shadow: 0 4px 20px rgba(0,0,0,0.1); padding: 32px; }
        h1, h2 { color: #27589c; margin-top:0; border-bottom: 2px solid #e0e6ed; padding-bottom: 8px; margin-bottom: 16px; }

        /* Form/Input Styles */
        select, input[type="number"], input[type="text"], button { 
            padding: 8px 14px; 
            border-radius: 5px; 
            border: 1px solid #ccc;
            font-size: 1em;
            transition: all 0.2s;
        }
        select:focus, input[type="number"]:focus, input[type="text"]:focus {
            border-color: #27589c;
            box-shadow: 0 0 0 2px rgba(39, 88, 156, 0.2);
            outline: none;
        }

        /* Button Styles */
        button { 
            background: #27589c; 
            color: #fff; 
            border: none; 
            cursor: pointer; 
            margin-right: 4px; /* Space between buttons */
        }
        button:hover { background: #1f457a; }

        /* Specific Buttons */
        .btn-positive { background: #41bb43; } /* For +ให้ดาว */
        .btn-positive:hover { background: #349c36; }
        .btn-negative { background: #d03b3b; } /* For -หักดาว */
        .btn-negative:hover { background: #a82e2e; }

        /* Layout and Utility */
        label { margin: 0 10px 0 0; }
        .role-switch { text-align: right; margin-bottom: 12px; padding-bottom: 8px; border-bottom: 1px dashed #ddd; }
        .nav { margin-bottom: 20px;}
        .nav button { margin-right: 8px; background: #5a7d9b; }
        .nav button:hover { background: #4a6a84; }

        /* Table Styles */
        table { width:100%; border-collapse: separate; border-spacing: 0; margin-top: 10px; }
        th, td { padding: 10px 12px; text-align: left; border-bottom: 1px solid #eee; }
        th { background: #eef2f7; color: #27589c; font-weight: bold; border-top: 1px solid #e0e6ed; }
        tr:nth-child(even) {background:#f9fbfc;}

        /* Status Colors */
        .star-balance { font-size: 2em; color: #ffbf00; text-align: center; margin: 20px 0; font-weight: bold; }
        .star-positive { color: #41bb43; font-weight: bold;}
        .star-negative { color: #d03b3b; font-weight: bold;}
        .approved { color: #22c55e;}
        .pending { color: #edb50a;}
        .rejected { color: #d03b3b;}
        .success-msg { color: #15803d; margin-top: 15px; padding: 8px; background: #dcfce7; border-radius: 5px; }
        .small { font-size: 0.96em;}
        .hide { display: none; }
    </style>
</head>
<body>
    <div class="container">
        <div class="role-switch">
            <label for="role">Login as:</label>
            <select id="role">
                <option value="student">👦 นักเรียน</option>
                <option value="teacher">👩‍🏫 ครู</option>
                <option value="admin">👨‍💼 ผู้บริหาร</option>
            </select>
            <span id="user-label"></span>
        </div>
        
        <div class="nav" id="teacher-nav" style="display:none">
            <button onclick="viewTeacher('students')">นักเรียนในห้อง</button>
            <button onclick="viewTeacher('approve')">อนุมัติของรางวัล</button>
            <button onclick="viewTeacher('stats')">สถิตินักเรียน</button>
        </div>
        <div class="nav" id="admin-nav" style="display:none">
            <button onclick="viewAdmin('school')">สถิติรวมโรงเรียน</button>
            <button onclick="viewAdmin('byClass')">รายห้อง</button>
            <button onclick="viewAdmin('byGrade')">รายชั้นปี</button>
        </div>

        <div id="student-view" class="">
            <h1>แดชบอร์ดนักเรียน</h1>
            <div class="star-balance" id="student-star-balance"></div>
            <h3>ประวัติ​​การได้รับ/โดนหักดาว</h3>
            <table id="student-history">
                <thead>
                    <tr><th>วันที่</th><th>จำนวน</th><th>เหตุผล</th><th>ครูผู้ให้/หัก</th></tr>
                </thead>
                <tbody></tbody>
            </table>
            <h3>แลกของรางวัล</h3>
            <form id="redeem-form">
                <label>
                    <select id="reward-select">
                        <option value="break">พัก 5 นาที (10 ดาว)</option>
                        <option value="stationery">คูปองเครื่องเขียน (12 ดาว)</option>
                        <option value="food">คูปองอาหาร/เครื่องดื่ม (15 ดาว)</option>
                    </select>
                </label>
                <button type="submit">ขอแลก</button>
            </form>
            <div class="success-msg hide" id="student-msg"></div>
            <h3>ประวัติการแลกของรางวัล</h3>
            <table>
                <thead>
                    <tr><th>ของรางวัล</th><th>วันที่ขอ</th><th>สถานะ</th></tr>
                </thead>
                <tbody id="student-redeem-history"></tbody>
            </table>
        </div>

        <div id="teacher-view" class="hide">
            <div id="teacher-students" style="">
                <h2>นักเรียนในชั้น 1/1</h2>
                <table>
                    <thead>
                        <tr><th>ชื่อ</th><th>ดาวคงเหลือ</th><th>เพิ่ม/หักดาว</th><th>ประวัติ/สถิติ</th></tr>
                    </thead>
                    <tbody id="teacher-studentlist"></tbody>
                </table>
            </div>
            <div id="teacher-approve" class="hide">
                <h2>อนุมัติรายการแลกของรางวัล</h2>
                <table>
                    <thead>
                        <tr><th>นักเรียน</th><th>ของรางวัล</th><th>วันที่ขอ</th><th>สถานะ</th><th>ยืนยัน/ปฏิเสธ</th></tr>
                    </thead>
                    <tbody id="teacher-approve-list"></tbody>
                </table>
            </div>
            <div id="teacher-stats" class="hide">
                <h2>ดูสถิติดาวของนักเรียน</h2>
                <select id="select-student-stats"></select>
                <div id="selected-student-stats"></div>
            </div>
            <div class="success-msg hide" id="teacher-msg"></div>
        </div>
        
        <div id="admin-view" class="hide">
            <div id="admin-school">
                <h2>สถิติรวมโรงเรียน</h2>
                <ul id="stat-school">
                    </ul>
            </div>
            <div id="admin-class" class="hide">
                <h2>รายห้อง</h2>
                <ul id="stat-class"></ul>
            </div>
            <div id="admin-grade" class="hide">
                <h2>รายชั้นปี</h2>
                <ul id="stat-grade"></ul>
            </div>
        </div>
    </div>
    <script>
        //--- Demo Data (เหมือนเดิม) ---
        let students = [
            { id: 1, name: 'พีท', class:'1/1', grade:1 },
            { id: 2, name: 'น้ำ', class:'1/1', grade:1 },
            { id: 3, name: 'แพรว', class:'2/1', grade:2 },
            { id: 4, name: 'เกมส์', class:'2/1', grade:2 }
        ];
        let _starHistory = [
            {student:1, date:'2025-11-25', amt:+2, reason:'โปรเจคดี', by:'ครูมยุรี'},
            {student:1, date:'2025-11-28', amt:-1, reason:'เสียงดัง', by:'ครูมยุรี'},
            {student:2, date:'2025-11-20', amt:+1, reason:'ช่วยเพื่อน', by:'ครูศักดิ์'},
            {student:3, date:'2025-11-19', amt:+3, reason:'สอบคะแนนดี', by:'ครูวิลาวัณย์'},
            {student:2, date:'2025-11-25', amt:-1, reason:'ลืมการบ้าน', by:'ครูศักดิ์'}
        ];
        let _redemptions = [
            {id:101,student:1, reward:'พัก 5 นาที', cost:10, date:'2025-11-27', status:'pending'},
            {id:102,student:2, reward:'คูปองเครื่องเขียน', cost:12, date:'2025-11-19', status:'approved'},
            {id:103,student:1, reward:'คูปองอาหาร/เครื่องดื่ม', cost:15, date:'2025-11-14', status:'rejected'}
        ];
        let rewardDefs = {
            break: { label:"พัก 5 นาที", cost:10 },
            stationery: { label:"คูปองเครื่องเขียน", cost:12 },
            food: { label:"คูปองอาหาร/เครื่องดื่ม", cost:15 }
        };
        
        //--- User context (เหมือนเดิม) ---
        let currentRole = 'student';
        let currentStudentId = 1; 
        let teacherClass = '1/1'; 

        //---- Functions (ปรับปรุงเล็กน้อย) ----
        document.getElementById('role').onchange = function(e) {
            currentRole = this.value;
            renderApp();
        };

        function renderApp() {
            // ปรับปรุงการซ่อน/แสดงหน้าจอหลัก
            document.getElementById('student-view').classList.toggle('hide', currentRole !== 'student');
            document.getElementById('teacher-view').classList.toggle('hide', currentRole !== 'teacher');
            document.getElementById('teacher-nav').style.display = (currentRole=='teacher'?'':'none');
            document.getElementById('admin-view').classList.toggle('hide', currentRole !== 'admin');
            document.getElementById('admin-nav').style.display = (currentRole=='admin'?'':'none');

            document.getElementById('user-label').textContent =
                (currentRole=="student"?" ["+students.find(s=>s.id===currentStudentId).name+"]":"");

            if (currentRole === 'student') renderStudent();
            if (currentRole === 'teacher') {
                viewTeacher('students');
                // renderTeacherStudents(); // จะถูกเรียกใน viewTeacher('students')
            }
            if (currentRole==='admin') {
                viewAdmin('school');
                // renderAdminStats(); // จะถูกเรียกใน viewAdmin('school')
            }
        }
        //------ Student Dashboard -------
        function sumStudentStars(id) {
            return _starHistory.filter(h=>h.student===id).reduce((s, tx) => s+tx.amt, 0)
                 - _redemptions.filter(r=>r.student===id && r.status!="rejected").reduce((s,r)=>s+r.cost,0);
        }
        function renderStudent() {
            // Star balance
            let stars = sumStudentStars(currentStudentId);
            document.getElementById('student-star-balance').textContent = `⭐ ${stars} ดาว`;
            
            // History
            let his = _starHistory.filter(h=>h.student===currentStudentId).sort((a,b)=> new Date(b.date) - new Date(a.date)); // เรียงจากใหม่ไปเก่า
            let rows = his.length?his.map(tx =>
                `<tr><td>${tx.date}</td>
                 <td class="${tx.amt>0?'star-positive':'star-negative'}">${tx.amt>0?'+':''}${tx.amt}</td>
                 <td>${tx.reason}</td>
                 <td>${tx.by}</td>
                </tr>`
            ).join('') : `<tr><td colspan=4 style="text-align:center;">-- ไม่มีข้อมูล --</td></tr>`;
            
            // ใช้ innerHTML เพื่อใส่เฉพาะ rows ลงใน tbody
            document.getElementById('student-history').querySelector('tbody').innerHTML = rows;

            // Redemptions
            let redeem = _redemptions.filter(r=>r.student==currentStudentId).sort((a,b)=> new Date(b.date) - new Date(a.date)); // เรียงจากใหม่ไปเก่า
            let rowsR = redeem.length ? redeem.map(r=>
                `<tr>
                 <td>${r.reward}</td>
                 <td>${r.date}</td>
                 <td class="${r.status}">${txtStatus(r.status)}</td>
                </tr>`
            ).join(''):`<tr><td colspan=3 style="text-align:center;">-- ไม่มีรายการ --</td></tr>`;
            document.getElementById('student-redeem-history').innerHTML = rowsR;

            document.getElementById('student-msg').classList.add('hide');
        }
        // Redeem reward (student)
        document.getElementById('redeem-form').onsubmit = function(e){
            e.preventDefault();
            let sel = document.getElementById('reward-select').value;
            let def = rewardDefs[sel];
            let msg = document.getElementById('student-msg');
            msg.classList.remove('hide'); // Show message container
            
            let stars = sumStudentStars(currentStudentId);
            if (stars>=def.cost) {
                // สร้าง ID แบบง่ายๆ
                let newId = _redemptions.reduce((max,r)=> Math.max(max,r.id), 0) + 1;
                
                _redemptions.unshift({id:newId, student:currentStudentId, reward:def.label, cost:def.cost,
                                      date: new Date().toISOString().slice(0,10),
                                      status:'pending' });
                msg.textContent = 'ส่งคำขอแลกของรางวัลแล้ว รอการอนุมัติ';
                renderStudent();
            } else {
                msg.textContent = 'คุณมีดาวไม่พอ!';
            }
            setTimeout(()=>{msg.classList.add('hide');},1900);
        };

        //----- Teacher -----
        function viewTeacher(tab) {
            document.getElementById('teacher-students').classList.toggle('hide', tab !== "students");
            document.getElementById('teacher-approve').classList.toggle('hide', tab !== "approve");
            document.getElementById('teacher-stats').classList.toggle('hide', tab !== "stats");
            document.getElementById('teacher-msg').classList.add('hide');
            
            // Re-render only the active tab
            if (tab=="students") renderTeacherStudents();
            if (tab=="approve") renderTeacherApprove();
            if (tab=="stats") renderTeacherStats();
        }
        function renderTeacherStudents() {
            // Only class 1/1 in demo
            let studs = students.filter(s=>s.class==teacherClass);
            let rows = studs.map(s=>
                `<tr>
                 <td>${s.name}</td>
                 <td>⭐ ${sumStudentStars(s.id)}</td>
                 <td>
                   <form onsubmit="return false;" data-sid="${s.id}" style="display:flex; gap:5px; align-items:center;">
                     <input type="number" value="1" min="1" max="5" style="width:45px;" id="add_${s.id}" />
                     <input type="text" id="why_${s.id}" placeholder="เหตุผล" style="width:100px;" required />
                     <button class="btn-positive small" onclick="teacherGiveStar(${s.id},true)">+ให้ดาว</button>
                     <button class="btn-negative small" onclick="teacherGiveStar(${s.id},false)">-หักดาว</button>
                   </form>
                 </td>
                 <td><button onclick="viewStudentStats(${s.id})">ดูประวัติ</button></td>
                </tr>`
            ).join('');
            document.getElementById('teacher-studentlist').innerHTML = rows;
        }
        window.teacherGiveStar = function(sid, give) {
            let amtInput = document.getElementById(`add_${sid}`);
            let reasonInput = document.getElementById(`why_${sid}`);

            let amt = parseInt(amtInput.value,10);
            let reason = reasonInput.value;
            
            if(isNaN(amt)||amt<=0) return false;
            if(!reason) { reasonInput.focus(); return false; }

            let by = 'คุณครู'; // สมมติว่าครูทุกคนใน demo เป็น "คุณครู"
            _starHistory.push({
                student: sid, date: new Date().toISOString().slice(0,10),
                amt:give?amt:-amt, reason, by
            });
            
            let msg = document.getElementById('teacher-msg');
            msg.classList.remove('hide');
            msg.textContent = give?'ให้ดาวสำเร็จ':'หักดาวสำเร็จ';
            
            // Clear inputs after giving star
            amtInput.value = '1';
            reasonInput.value = '';
            
            renderTeacherStudents();
            setTimeout(()=>{msg.classList.add('hide');},1500);
            return false;
        };
        window.viewStudentStats = function(sid) {
            viewTeacher('stats');
            document.getElementById('select-student-stats').value=sid;
            renderStudentStatsSelection();
        }

        // Approve/Reject rewards (teacher)
        function renderTeacherApprove() {
            let studs = students.filter(s=>s.class==teacherClass).map(s=>s.id);
            let pend = _redemptions.filter(r=>r.status=='pending' && studs.includes(r.student));
            let rows = pend.length?pend.map(r=>{
                let stu = students.find(s=>s.id===r.student);
                return `<tr>
                       <td>${stu.name}</td>
                       <td>${r.reward} (${r.cost} ดาว)</td>
                       <td>${r.date}</td>
                       <td class="pending">รออนุมัติ</td>
                       <td>
                            <button class="btn-positive" onclick="approveReward(${r.id},true)">อนุมัติ</button>
                            <button class="btn-negative" onclick="approveReward(${r.id},false)">ปฏิเสธ</button>
                       </td>
                       </tr>`;
            }).join(''):`<tr><td colspan=5 style="text-align:center;">-- ไม่มีรายการรออนุมัติ --</td></tr>`;
            document.getElementById('teacher-approve-list').innerHTML = rows;
        }
        window.approveReward = function(rid, yes) {
            let r = _redemptions.find(rr=>rr.id==rid);
            if(r) r.status = yes?'approved':'rejected';
            
            let msg = document.getElementById('teacher-msg');
            msg.classList.remove('hide');
            msg.textContent = yes?"อนุมัติของรางวัลแล้ว":"ปฏิเสธของรางวัลเรียบร้อย";
            
            renderTeacherApprove();
            // ต้องเรียก renderStudent() ด้วยเผื่อครูดูหน้าตัวเองอยู่
            if (currentRole === 'student') renderStudent(); 

            setTimeout(()=>{msg.classList.add('hide');},1750);
        }

        // Teacher: Stats
        function renderTeacherStats() {
            let studs = students.filter(s=>s.class==teacherClass);
            let opts = studs.map(s=>
                `<option value="${s.id}" ${s.id==studs[0].id?'selected':''}>${s.name}</option>`).join('');
            document.getElementById('select-student-stats').innerHTML = opts;
            renderStudentStatsSelection();
            document.getElementById('select-student-stats').onchange = function(){
                renderStudentStatsSelection();
            };
        }
        function renderStudentStatsSelection() {
            let sid = parseInt(document.getElementById('select-student-stats').value,10);
            let sup = students.find(s=>s.id==sid);
            let stars = sumStudentStars(sid);
            let h = _starHistory.filter(h=>h.student==sid).sort((a,b)=> new Date(b.date) - new Date(a.date))
                        .map(hh =>
                           `<tr><td>${hh.date}</td>
                            <td class="${hh.amt>0?'star-positive':'star-negative'}">${hh.amt>0?'+':''}${hh.amt}</td>
                            <td>${hh.reason}</td>
                            <td>${hh.by}</td>
                           </tr>` ).join('');
            if(!h) h='<tr><td colspan=4 style="text-align:center;">-- ไม่มีข้อมูล --</td></tr>';
            
            // เพิ่มตารางประวัติการแลกของรางวัล
            let redeem = _redemptions.filter(r=>r.student==sid).sort((a,b)=> new Date(b.date) - new Date(a.date));
            let rowsR = redeem.length ? redeem.map(r=>
                `<tr>
                 <td>${r.reward}</td>
                 <td>${r.date}</td>
                 <td class="${r.status}">${txtStatus(r.status)}</td>
                </tr>`
            ).join(''):`<tr><td colspan=3 style="text-align:center;">-- ไม่มีรายการ --</td></tr>`;

            document.getElementById('selected-student-stats').innerHTML = 
                 `<div style="margin-bottom:15px;">ชื่อ: <b>${sup.name}</b>, ชั้น: <b>${sup.class}</b><br>⭐ ดาวคงเหลือ: <b class="star-positive" style="font-size:1.2em;">${stars}</b></div>
                  <h4>ประวัติการให้/หักดาว</h4>
                  <table><thead><tr><th>วันที่</th><th>จำนวน</th><th>เหตุผล</th><th>ครูผู้ให้/หัก</th></tr></thead><tbody>${h}</tbody></table>
                  <h4>ประวัติการแลกของรางวัล</h4>
                  <table><thead><tr><th>ของรางวัล</th><th>วันที่ขอ</th><th>สถานะ</th></tr></thead><tbody>${rowsR}</tbody></table>`;
        }

        //------ Admin (เหมือนเดิม) ------
        function viewAdmin(tab) {
            document.getElementById('admin-school').classList.toggle('hide', tab !== 'school');
            document.getElementById('admin-class').classList.toggle('hide', tab !== 'byClass');
            document.getElementById('admin-grade').classList.toggle('hide', tab !== 'byGrade');
            renderAdminStats(tab);
        }
        function renderAdminStats(tab) {
            // by school
            if(!tab || tab=='school'){
                let total = students.reduce((sum,s)=>sum+sumStudentStars(s.id),0);
                let tops = students.map(s=>({name:s.name,stars:sumStudentStars(s.id)}))
                                     .sort((a,b)=>b.stars-a.stars).slice(0,3); // แสดง Top 3
                document.getElementById('stat-school').innerHTML =
                    `<li style="font-size:1.1em;">⭐ ดาวรวมทั้งหมด: <b>${total}</b></li>
                       <hr>
                       <li>อันดับ 1: <b>${tops[0].name} (${tops[0].stars})</b></li>
                       <li>อันดับ 2: <b>${tops[1]?tops[1].name+' ('+tops[1].stars+')':'-'}</b></li>
                       <li>อันดับ 3: <b>${tops[2]?tops[2].name+' ('+tops[2].stars+')':'-'}</b></li>`;
            }
            // by class
            if(tab=='byClass'){
                let classes = [...new Set(students.map(s=>s.class))];
                document.getElementById('stat-class').innerHTML =
                   classes.map(klass=>{
                       let ss = students.filter(s=>s.class==klass);
                       let stars = ss.reduce((sum,s)=>sum+sumStudentStars(s.id),0);
                       return `<li>ห้อง ${klass}: ดาวรวม <b>${stars}</b> (${ss.length} คน)</li>`;
                   }).join('');
            }
            // by grade
            if(tab=='byGrade'){
                let grades = [...new Set(students.map(s=>s.grade))];
                document.getElementById('stat-grade').innerHTML =
                    grades.map(gr=>{
                        let ss = students.filter(s=>s.grade==gr);
                        let stars = ss.reduce((sum,s)=>sum+sumStudentStars(s.id),0);
                        return `<li>ชั้นป.${gr}: ดาวรวม <b>${stars}</b> (${ss.length} คน)</li>`;
                    }).join('');
            }
        }
        function txtStatus(status) {
            if(status=='pending') return 'รออนุมัติ';
            if(status=='approved') return 'อนุมัติแล้ว';
            if(status=='rejected') return 'ถูกปฏิเสธ';
            return status;
        }
        //-- First boot
        renderApp();
    </script>
</body>
</html>
