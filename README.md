<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Voila Bin - Trash Stack</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      background: linear-gradient(135deg, #1e1e2f, #2a2a40);
      color: #ffffff;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 40px 20px;
    }

    /* Animated Title */
    .title-container {
      text-align: center;
      margin-bottom: 35px;
    }

    .animated-title {
      font-size: 3.5rem;
      font-weight: 800;
      letter-spacing: 3px;
      text-transform: uppercase;
      background: linear-gradient(90deg, #ff6b6b, #feca57, #48dbfb, #ff9ff3, #ff6b6b);
      background-size: 300% 300%;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      animation: gradientFlow 4s ease infinite, floatTitle 3s ease-in-out infinite;
    }

    .subtitle {
      color: #a4b0be;
      font-size: 1rem;
      margin-top: 8px;
    }

    @keyframes gradientFlow {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    @keyframes floatTitle {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }

    /* Main Board Layout */
    .board {
      display: flex;
      gap: 30px;
      width: 100%;
      max-width: 900px;
      flex-wrap: wrap;
      justify-content: center;
    }

    .column {
      background: rgba(255, 255, 255, 0.06);
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-radius: 16px;
      padding: 25px;
      flex: 1;
      min-width: 320px;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
    }

    .column h2 {
      font-size: 1.4rem;
      margin-bottom: 18px;
      padding-bottom: 10px;
      border-bottom: 2px solid rgba(255, 255, 255, 0.1);
      display: flex;
      align-items: center;
      gap: 10px;
    }

    /* CSS-Only Add Task Drawer */
    .toggle-checkbox {
      display: none;
    }

    .add-btn {
      display: inline-block;
      background: #48dbfb;
      color: #1e1e2f;
      font-weight: 700;
      padding: 10px 18px;
      border-radius: 8px;
      cursor: pointer;
      margin-bottom: 18px;
      transition: transform 0.2s, background 0.2s;
    }

    .add-btn:hover {
      background: #0abde3;
      transform: scale(1.03);
    }

    .new-task-box {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease, margin-bottom 0.4s ease;
    }

    #toggle-new:checked ~ .new-task-box {
      max-height: 150px;
      margin-bottom: 18px;
    }

    .new-task-input {
      width: 100%;
      padding: 12px;
      border-radius: 8px;
      border: 1px solid #48dbfb;
      background: #1e1e2f;
      color: #fff;
      font-size: 0.95rem;
      margin-bottom: 8px;
    }

    .hint-text {
      font-size: 0.8rem;
      color: #a4b0be;
    }

    /* Task Cards & Trash Stack Mechanics */
    .task-list, .trash-stack {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    /* Trash Stack Visual Stacking Effect */
    .trash-stack {
      flex-direction: column-reverse;
      background: rgba(255, 107, 107, 0.05);
      border: 2px dashed rgba(255, 107, 107, 0.4);
      border-radius: 12px;
      padding: 15px;
      min-height: 220px;
      justify-content: flex-start;
    }

    .task-card {
      background: #2f3542;
      padding: 14px 16px;
      border-radius: 10px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-left: 4px solid #48dbfb;
      transition: all 0.3s ease;
      animation: slideIn 0.3s ease;
    }

    @keyframes slideIn {
      from { opacity: 0; transform: translateY(-10px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .trash-card {
      background: #3d2c35;
      border-left: 4px solid #ff6b6b;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.25);
    }

    .trash-card span {
      text-decoration: line-through;
      color: #dfe4ea;
    }

    .action-btn {
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 0.82rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
    }

    .to-trash-btn {
      background: rgba(255, 107, 107, 0.2);
      color: #ff6b6b;
      border: 1px solid #ff6b6b;
    }

    .to-trash-btn:hover {
      background: #ff6b6b;
      color: #fff;
    }

    .delete-forever-btn {
      background: #ff4757;
      color: #fff;
      border: none;
    }

    .delete-forever-btn:hover {
      background: #ff6b81;
      transform: scale(1.05);
    }

    /* Hide/Show Logic Using Checkboxes (Pure CSS) */
    /* Initially hide items in trash stack */
    .trash-item {
      display: none;
    }

    /* Task 1 Controls */
    #trash-1:checked ~ .board .active-1 { display: none; }
    #trash-1:checked ~ .board .trash-1 { display: flex; }
    #perm-1:checked ~ .board .trash-1 { display: none; }

    /* Task 2 Controls */
    #trash-2:checked ~ .board .active-2 { display: none; }
    #trash-2:checked ~ .board .trash-2 { display: flex; }
    #perm-2:checked ~ .board .trash-2 { display: none; }

    /* Task 3 Controls */
    #trash-3:checked ~ .board .active-3 { display: none; }
    #trash-3:checked ~ .board .trash-3 { display: flex; }
    #perm-3:checked ~ .board .trash-3 { display: none; }

    /* Custom Added Task Controls */
    .custom-task { display: none; }
    #add-custom:checked ~ .board .custom-task { display: flex; }
    #trash-custom:checked ~ .board .custom-task { display: none; }
    #trash-custom:checked ~ .board .trash-custom { display: flex; }
    #perm-custom:checked ~ .board .trash-custom { display: none; }

    .save-badge {
      display: inline-block;
      background: #2ed573;
      color: #1e1e2f;
      padding: 6px 12px;
      border-radius: 6px;
      font-weight: 700;
      font-size: 0.85rem;
      cursor: pointer;
    }
  </style>
</head>
<body>

  <!-- Hidden State Checkboxes (Must be before .board for CSS sibling selectors) -->
  <input type="checkbox" id="trash-1" class="toggle-checkbox">
  <input type="checkbox" id="perm-1" class="toggle-checkbox">

  <input type="checkbox" id="trash-2" class="toggle-checkbox">
  <input type="checkbox" id="perm-2" class="toggle-checkbox">

  <input type="checkbox" id="trash-3" class="toggle-checkbox">
  <input type="checkbox" id="perm-3" class="toggle-checkbox">

  <input type="checkbox" id="add-custom" class="toggle-checkbox">
  <input type="checkbox" id="trash-custom" class="toggle-checkbox">
  <input type="checkbox" id="perm-custom" class="toggle-checkbox">

  <!-- Animated Title -->
  <div class="title-container">
    <h1 class="animated-title">Voila Bin</h1>
    <p class="subtitle">Pure HTML & CSS Interactive Trash Stack</p>
  </div>

  <!-- Main Workspace -->
  <div class="board">

    <!-- Left Column: Active Tasks -->
    <div class="column">
      <h2>📋 Active Tasks</h2>

      <input type="checkbox" id="toggle-new" class="toggle-checkbox">
      <label for="toggle-new" class="add-btn">+ New Task</label>

      <div class="new-task-box">
        <input type="text" class="new-task-input" placeholder="Type a task note here..." value="Finish Web Assignment">
        <label for="add-custom" class="save-badge">Add to List</label>
        <p class="hint-text" style="margin-top:6px;">(Pure CSS uses pre-wired state toggles without JS)</p>
      </div>

      <div class="task-list">
        <div class="task-card active-1">
          <span>Design Voila Bin UI</span>
          <label for="trash-1" class="action-btn to-trash-btn">Move to Bin</label>
        </div>

        <div class="task-card active-2">
          <span>Push index.html to GitHub</span>
          <label for="trash-2" class="action-btn to-trash-btn">Move to Bin</label>
        </div>

        <div class="task-card active-3">
          <span>Review CSS Animations</span>
          <label for="trash-3" class="action-btn to-trash-btn">Move to Bin</label>
        </div>

        <div class="task-card custom-task">
          <span>New Custom Task</span>
          <label for="trash-custom" class="action-btn to-trash-btn">Move to Bin</label>
        </div>
      </div>
    </div>

    <!-- Right Column: Trash Stack -->
    <div class="column">
      <h2>🗑️ Trash Stack (LIFO)</h2>
      <div class="trash-stack">

        <div class="task-card trash-card trash-item trash-1">
          <span>Design Voila Bin UI</span>
          <label for="perm-1" class="action-btn delete-forever-btn">Delete Forever</label>
        </div>

        <div class="task-card trash-card trash-item trash-2">
          <span>Push index.html to GitHub</span>
          <label for="perm-2" class="action-btn delete-forever-btn">Delete Forever</label>
        </div>

        <div class="task-card trash-card trash-item trash-3">
          <span>Review CSS Animations</span>
          <label for="perm-3" class="action-btn delete-forever-btn">Delete Forever</label>
        </div>

        <div class="task-card trash-card trash-item trash-custom">
          <span>New Custom Task</span>
          <label for="perm-custom" class="action-btn delete-forever-btn">Delete Forever</label>
        </div>

      </div>
    </div>

  </div>

</body>
</html>
