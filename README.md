# NguyenThiVan:root{
  --accent: #e94d58;
  --btn-width: 150px;
  --btn-height: 50px;
  --radius: 30px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  background: whitesmoke;
  font-family: Verdana, Geneva, Tahoma, sans-serif;
  padding: 20px;
}

/* Keep images responsive */
.gif {
  max-width: 100%;
  height: auto;
  display: block;
}

h2 {
  text-align: center;
  font-size: 1.5rem;
  color: var(--accent);
  margin: 15px 0;
}

/* Make the group a positioned flex container */
.btn-group {
  width: 100%;
  max-width: 700px;
  height: var(--btn-height);
  display: flex;
  justify-content: center;
  gap: 40px;          /* use gap instead of manual margins */
  margin-top: 50px;
  position: relative; /* safe positioning if needed later */
}

/* Use a class instead of styling every button globally */
.btn {
  width: var(--btn-width);
  height: var(--btn-height);
  color: white;
  font-size: 1.1rem;
  border-radius: var(--radius);
  cursor: pointer;
  box-shadow: 0 2px 4px rgba(0,0,0,0.25);
  border: 2px solid var(--accent);
  outline: none;
  transition: transform .15s ease, background .15s ease, color .15s ease;
}

/* primary and secondary styles */
.btn.primary {
  background: var(--accent);
  color: #fff;
}

.btn.ghost {
  background: #fff;
  color: var(--accent);
}

/* focus & hover for accessibility & polish */
.btn:focus-visible {
  box-shadow: 0 0 0 4px rgba(233,77,88,0.15);
}

.btn:hover {
  transform: translateY(-3px);
}

/* Responsive tweaks */
@media (max-width: 480px) {
  .btn-group {
    gap: 12px;
    flex-wrap: wrap;
    justify-content: center;
  }
  .btn { width: 120px; height: 44px; }
  h2 { font-size: 1.2rem; }
}
