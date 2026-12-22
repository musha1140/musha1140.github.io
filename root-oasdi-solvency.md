<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="robots" content="noindex, nofollow">
  <title>Social Security solvency, 1983 to 2045 · gas-lighting</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    html, body {
      margin: 0;
      padding: 0;
      background-color: #000000;
      color: #ededed;
      font-family: "Inter", ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      font-size: 16px;
      line-height: 1.68;
      -webkit-font-smoothing: antialiased;
      text-rendering: optimizeLegibility;
    }
    body[data-theme="light"] {
      background-color: #ffffff;
      color: #111111;
    }
    .mono {
      font-family: "JetBrains Mono", "Fira Code", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      font-variant-numeric: tabular-nums;
    }
    .math-serif {
      font-family: "Latin Modern Math", "STIX Two Math", "Cambria Math", "Times New Roman", Georgia, serif;
      font-size: 1.22rem;
      letter-spacing: 0.01em;
    }
    .math-serif i, .m-it { font-style: italic; }

    .site-bar {
      position: sticky;
      top: 0;
      z-index: 45;
      height: 56px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0 clamp(16px, 4vw, 40px);
      background-color: rgba(0, 0, 0, 0.84);
      backdrop-filter: blur(12px);
      -webkit-backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
    }
    body[data-theme="light"] .site-bar {
      background-color: rgba(255, 255, 255, 0.88);
      border-bottom-color: rgba(0, 0, 0, 0.08);
    }
    .brand-link {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      color: inherit;
      text-decoration: none;
      font-size: 15px;
      font-weight: 600;
      letter-spacing: -0.01em;
    }
    .brand-link svg {
      transition: stroke 0.2s ease, transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .brand-link:hover svg {
      stroke: #10b981;
      transform: rotate(30deg);
    }
    .nav-row {
      display: flex;
      align-items: center;
      gap: 16px;
      font-size: 13px;
    }
    .nav-a {
      color: rgba(237, 237, 237, 0.56);
      text-decoration: none;
      transition: color 0.15s ease;
    }
    .nav-a:hover { color: #10b981; }
    body[data-theme="light"] .nav-a { color: rgba(17, 17, 17, 0.56); }
    body[data-theme="light"] .nav-a:hover { color: #059669; }
    .theme-btn {
      background: none;
      border: 0;
      padding: 4px;
      color: rgba(237, 237, 237, 0.56);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      transition: color 0.15s ease;
    }
    .theme-btn:hover { color: #10b981; }
    body[data-theme="light"] .theme-btn { color: rgba(17, 17, 17, 0.56); }

    .prose-col {
      max-width: 44rem;
      margin: 0 auto;
      padding: 0 20px;
    }
    .wide-col {
      max-width: 68rem;
      margin: 0 auto;
      padding: 0 clamp(16px, 3.5vw, 36px);
    }

    .opening {
      padding-top: clamp(36px, 6vh, 64px);
      padding-bottom: 18px;
    }
    .kicker {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.26em;
      color: #10b981;
      margin: 0 0 14px;
    }
    body[data-theme="light"] .kicker { color: #059669; }
    h1.essay-title {
      margin: 0 0 18px;
      font-size: clamp(1.85rem, 3.6vw, 2.65rem);
      font-weight: 600;
      line-height: 1.16;
      letter-spacing: -0.025em;
    }
    p.lead {
      margin: 0;
      font-size: 1.11rem;
      line-height: 1.72;
      color: rgba(237, 237, 237, 0.74);
    }
    body[data-theme="light"] p.lead { color: rgba(17, 17, 17, 0.72); }

    .horizon-wrap {
      margin-top: 26px;
      margin-bottom: 42px;
      scroll-margin-top: 68px;
    }
    .canvas-frame {
      position: relative;
      width: 100%;
      height: clamp(320px, 46vh, 430px);
    }
    #horizon-canvas {
      width: 100%;
      height: 100%;
      display: block;
      cursor: crosshair;
    }

    .trace-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: baseline;
      justify-content: space-between;
      gap: 12px 28px;
      padding: 14px 0 16px;
      border-top: 1px solid rgba(255, 255, 255, 0.1);
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }
    body[data-theme="light"] .trace-bar {
      border-top-color: rgba(0, 0, 0, 0.1);
      border-bottom-color: rgba(0, 0, 0, 0.1);
    }
    .trace-paths {
      display: flex;
      flex-wrap: wrap;
      gap: 6px 18px;
    }
    .path-pick {
      background: none;
      border: 0;
      padding: 3px 0;
      font-size: 12.5px;
      color: rgba(237, 237, 237, 0.45);
      cursor: pointer;
      border-bottom: 1px solid transparent;
      transition: color 0.15s ease, border-color 0.15s ease;
    }
    .path-pick:hover { color: rgba(237, 237, 237, 0.88); }
    body[data-theme="light"] .path-pick { color: rgba(17, 17, 17, 0.48); }
    body[data-theme="light"] .path-pick:hover { color: #111111; }
    .path-pick.is-traced {
      color: #10b981;
      border-bottom-color: #10b981;
    }
    body[data-theme="light"] .path-pick.is-traced {
      color: #059669;
      border-bottom-color: #059669;
    }
    .path-pick.is-traced.is-zero {
      color: #ef4444;
      border-bottom-color: #ef4444;
    }

    .live-readout {
      display: flex;
      flex-wrap: wrap;
      gap: 10px 24px;
      margin-top: 14px;
      font-size: 12.5px;
      color: rgba(237, 237, 237, 0.68);
    }
    body[data-theme="light"] .live-readout { color: rgba(17, 17, 17, 0.68); }
    .readout-num {
      color: #10b981;
      font-weight: 600;
    }
    body[data-theme="light"] .readout-num { color: #059669; }
    .readout-num.is-zero { color: #ef4444 !important; }
    .trace-note {
      margin: 10px 0 0;
      font-size: 14px;
      color: rgba(237, 237, 237, 0.78);
      max-width: 56rem;
    }
    body[data-theme="light"] .trace-note { color: rgba(17, 17, 17, 0.78); }

    details.tune-drawer {
      margin-top: 14px;
    }
    details.tune-drawer > summary {
      list-style: none;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 12px;
      letter-spacing: 0.06em;
      color: rgba(237, 237, 237, 0.5);
      user-select: none;
      transition: color 0.15s ease;
    }
    details.tune-drawer > summary::-webkit-details-marker { display: none; }
    details.tune-drawer > summary:hover,
    details.tune-drawer[open] > summary { color: #10b981; }
    body[data-theme="light"] details.tune-drawer > summary { color: rgba(17, 17, 17, 0.52); }
    body[data-theme="light"] details.tune-drawer[open] > summary { color: #059669; }

    .lever-strip {
      margin-top: 16px;
      padding-top: 16px;
      border-top: 1px solid rgba(255, 255, 255, 0.07);
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(205px, 1fr));
      gap: 18px 28px;
    }
    body[data-theme="light"] .lever-strip { border-top-color: rgba(0, 0, 0, 0.08); }
    .lever-item { display: flex; flex-direction: column; gap: 5px; }
    .lever-head {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      color: rgba(237, 237, 237, 0.66);
    }
    body[data-theme="light"] .lever-head { color: rgba(17, 17, 17, 0.68); }
    .lever-val { color: #10b981; }
    body[data-theme="light"] .lever-val { color: #059669; }

    input[type="range"].hair-range {
      -webkit-appearance: none;
      appearance: none;
      width: 100%;
      height: 2px;
      background: rgba(255, 255, 255, 0.18);
      outline: none;
      margin: 6px 0;
      cursor: pointer;
    }
    body[data-theme="light"] input[type="range"].hair-range {
      background: rgba(0, 0, 0, 0.18);
    }
    input[type="range"].hair-range::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: #10b981;
      border: 0;
      cursor: pointer;
    }
    input[type="range"].hair-range::-moz-range-thumb {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: #10b981;
      border: 0;
      cursor: pointer;
    }
    .inline-switches {
      grid-column: 1 / -1;
      display: flex;
      flex-wrap: wrap;
      gap: 14px 24px;
      padding-top: 4px;
      font-size: 12px;
    }
    .text-toggle {
      background: none;
      border: 0;
      padding: 0;
      text-align: left;
      color: rgba(237, 237, 237, 0.48);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 7px;
      font-size: 12px;
      transition: color 0.15s ease;
    }
    .text-toggle:hover { color: rgba(237, 237, 237, 0.88); }
    body[data-theme="light"] .text-toggle { color: rgba(17, 17, 17, 0.52); }
    body[data-theme="light"] .text-toggle:hover { color: #111111; }
    .text-toggle .dot-ind {
      flex-shrink: 0;
      width: 6px;
      height: 6px;
      border-radius: 50%;
      background-color: rgba(255, 255, 255, 0.25);
    }
    body[data-theme="light"] .text-toggle .dot-ind { background-color: rgba(0, 0, 0, 0.25); }
    .text-toggle.is-on { color: #10b981; }
    body[data-theme="light"] .text-toggle.is-on { color: #059669; }
    .text-toggle.is-on .dot-ind { background-color: #10b981; }
    body[data-theme="light"] .text-toggle.is-on .dot-ind { background-color: #059669; }
    .text-toggle.is-risk.is-on { color: #ef4444; }
    .text-toggle.is-risk.is-on .dot-ind { background-color: #ef4444; }

    .essay-body {
      padding-bottom: 96px;
      font-size: 1.04rem;
      line-height: 1.78;
    }
    .essay-body h2 {
      margin: 52px 0 14px;
      font-size: 1.35rem;
      font-weight: 600;
      letter-spacing: -0.015em;
    }
    .essay-body p {
      margin: 0 0 18px;
      color: rgba(237, 237, 237, 0.82);
    }
    body[data-theme="light"] .essay-body p { color: rgba(17, 17, 17, 0.82); }

    a.wiki-term {
      color: inherit;
      text-decoration: underline;
      text-decoration-style: dotted;
      text-decoration-color: rgba(16, 185, 129, 0.82);
      text-underline-offset: 3px;
      cursor: pointer;
      transition: color 0.15s ease, text-decoration-color 0.15s ease;
    }
    a.wiki-term:hover,
    a.wiki-term.is-open {
      color: #10b981;
      text-decoration-color: #10b981;
    }
    body[data-theme="light"] a.wiki-term {
      text-decoration-color: rgba(5, 150, 105, 0.78);
    }
    body[data-theme="light"] a.wiki-term:hover,
    body[data-theme="light"] a.wiki-term.is-open {
      color: #059669;
      text-decoration-color: #059669;
    }

    sup.cite {
      font-size: 0.72em;
      line-height: 0;
      margin-left: 1px;
    }
    sup.cite a {
      color: #10b981;
      text-decoration: none;
      font-family: "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    }
    sup.cite a:hover { text-decoration: underline; }
    body[data-theme="light"] sup.cite a { color: #059669; }

    details.ns-eq {
      margin: 26px 0;
      padding: 14px 0;
      border-top: 1px solid rgba(255, 255, 255, 0.1);
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
    }
    body[data-theme="light"] details.ns-eq {
      border-top-color: rgba(0, 0, 0, 0.1);
      border-bottom-color: rgba(0, 0, 0, 0.1);
    }
    details.ns-eq > summary {
      list-style: none;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }
    details.ns-eq > summary::-webkit-details-marker { display: none; }
    .ns-eq-math {
      overflow-x: auto;
      padding: 2px 0;
    }
    .ns-eq-q {
      flex-shrink: 0;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      border: 1.5px solid rgba(16, 185, 129, 0.75);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 12px;
      font-weight: 700;
      color: #10b981;
      transition: background-color 0.15s ease, color 0.15s ease;
    }
    body[data-theme="light"] .ns-eq-q {
      border-color: rgba(5, 150, 105, 0.8);
      color: #059669;
    }
    details.ns-eq > summary:hover .ns-eq-q,
    details.ns-eq[open] .ns-eq-q {
      background-color: #10b981;
      color: #000000;
    }
    body[data-theme="light"] details.ns-eq > summary:hover .ns-eq-q,
    body[data-theme="light"] details.ns-eq[open] .ns-eq-q {
      background-color: #059669;
      color: #ffffff;
    }
    .ns-eq-body {
      margin-top: 14px;
      padding-top: 12px;
      border-top: 1px solid rgba(255, 255, 255, 0.06);
      font-size: 0.92rem;
      line-height: 1.62;
      color: rgba(237, 237, 237, 0.68);
    }
    body[data-theme="light"] .ns-eq-body {
      border-top-color: rgba(0, 0, 0, 0.06);
      color: rgba(17, 17, 17, 0.72);
    }
    .sym-grid {
      display: grid;
      grid-template-columns: max-content 1fr;
      gap: 6px 18px;
      margin-top: 8px;
    }
    .sym-key { color: #10b981; }
    body[data-theme="light"] .sym-key { color: #059669; }

    .flow-diagram {
      margin: 30px 0;
      width: 100%;
      height: auto;
      display: block;
    }

    .ledger-wrap {
      margin: 28px 0 34px;
      overflow-x: auto;
    }
    table.ledger {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
    }
    table.ledger th, table.ledger td {
      padding: 8px 10px;
      text-align: right;
      border-bottom: 1px solid rgba(255, 255, 255, 0.08);
      white-space: nowrap;
    }
    body[data-theme="light"] table.ledger th,
    body[data-theme="light"] table.ledger td {
      border-bottom-color: rgba(0, 0, 0, 0.08);
    }
    table.ledger th:first-child, table.ledger td:first-child { text-align: left; padding-left: 0; }
    table.ledger th:last-child, table.ledger td:last-child { padding-right: 0; }
    table.ledger th {
      font-weight: 500;
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: rgba(237, 237, 237, 0.46);
    }
    body[data-theme="light"] table.ledger th { color: rgba(17, 17, 17, 0.5); }
    table.ledger td { color: rgba(237, 237, 237, 0.82); }
    body[data-theme="light"] table.ledger td { color: rgba(17, 17, 17, 0.82); }
    .pos-num { color: #10b981 !important; }
    body[data-theme="light"] .pos-num { color: #059669 !important; }

    .notes-dock {
      position: sticky;
      top: 56px;
      z-index: 30;
      margin: 18px 0 24px;
      padding: 10px 0;
      background-color: rgba(0, 0, 0, 0.88);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      border-top: 1px solid rgba(255, 255, 255, 0.1);
      border-bottom: 1px solid rgba(255, 255, 255, 0.1);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 8px 18px;
      font-size: 12px;
      color: rgba(237, 237, 237, 0.66);
    }
    body[data-theme="light"] .notes-dock {
      background-color: rgba(255, 255, 255, 0.9);
      border-top-color: rgba(0, 0, 0, 0.1);
      border-bottom-color: rgba(0, 0, 0, 0.1);
      color: rgba(17, 17, 17, 0.68);
    }
    .dock-metrics {
      display: flex;
      flex-wrap: wrap;
      gap: 6px 18px;
    }
    .dock-jump {
      background: none;
      border: 0;
      padding: 0;
      color: rgba(237, 237, 237, 0.52);
      cursor: pointer;
      font-size: 11.5px;
      transition: color 0.15s ease;
    }
    .dock-jump:hover { color: #10b981; }
    body[data-theme="light"] .dock-jump { color: rgba(17, 17, 17, 0.56); }
    body[data-theme="light"] .dock-jump:hover { color: #059669; }

    .outcome-entry {
      margin: 30px 0;
      padding-left: 16px;
      border-left: 1px solid rgba(255, 255, 255, 0.15);
      transition: border-color 0.18s ease;
    }
    body[data-theme="light"] .outcome-entry { border-left-color: rgba(0, 0, 0, 0.16); }
    .outcome-entry:hover, .outcome-entry.is-linked {
      border-left-color: #10b981;
    }
    .outcome-entry.is-zero-entry:hover, .outcome-entry.is-zero-entry.is-linked {
      border-left-color: #ef4444;
    }
    .outcome-head {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      gap: 12px;
      flex-wrap: wrap;
      margin-bottom: 6px;
    }
    .outcome-title-btn {
      background: none;
      border: 0;
      padding: 0;
      text-align: left;
      font-size: 1.05rem;
      font-weight: 600;
      color: inherit;
      cursor: pointer;
      transition: color 0.15s ease;
    }
    .outcome-title-btn:hover { color: #10b981; }
    .outcome-entry.is-zero-entry .outcome-title-btn:hover { color: #ef4444; }
    .outcome-stat {
      font-size: 12px;
      color: #10b981;
    }
    body[data-theme="light"] .outcome-stat { color: #059669; }
    .outcome-stat.zero-stat { color: #ef4444; }
    .outcome-entry p {
      margin: 0 0 12px;
      font-size: 0.98rem;
      color: rgba(237, 237, 237, 0.75);
    }
    body[data-theme="light"] .outcome-entry p { color: rgba(17, 17, 17, 0.75); }

    .note-controls {
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px dashed rgba(255, 255, 255, 0.1);
      display: flex;
      flex-direction: column;
      gap: 10px;
    }
    body[data-theme="light"] .note-controls { border-top-color: rgba(0, 0, 0, 0.12); }
    .note-slider-row {
      display: grid;
      grid-template-columns: minmax(150px, 210px) 1fr max-content;
      align-items: center;
      gap: 12px;
      font-size: 12px;
      color: rgba(237, 237, 237, 0.65);
    }
    body[data-theme="light"] .note-slider-row { color: rgba(17, 17, 17, 0.68); }
    @media (max-width: 540px) {
      .note-slider-row {
        grid-template-columns: 1fr max-content;
      }
      .note-slider-row input[type="range"] {
        grid-column: 1 / -1;
      }
    }
    .note-toggles {
      display: flex;
      flex-wrap: wrap;
      gap: 10px 20px;
    }
    .note-verdict {
      font-size: 12px;
      color: rgba(237, 237, 237, 0.58);
    }
    body[data-theme="light"] .note-verdict { color: rgba(17, 17, 17, 0.62); }

    details.wiki-ledger {
      margin: 46px 0 24px;
      padding: 16px 0;
      border-top: 1px solid rgba(255, 255, 255, 0.12);
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
      scroll-margin-top: 70px;
    }
    body[data-theme="light"] details.wiki-ledger {
      border-top-color: rgba(0, 0, 0, 0.12);
      border-bottom-color: rgba(0, 0, 0, 0.12);
    }
    details.wiki-ledger > summary {
      list-style: none;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      font-size: 11.5px;
      text-transform: uppercase;
      letter-spacing: 0.22em;
      color: #10b981;
      user-select: none;
    }
    details.wiki-ledger > summary::-webkit-details-marker { display: none; }
    body[data-theme="light"] details.wiki-ledger > summary { color: #059669; }
    .wiki-grid {
      margin-top: 18px;
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
      gap: 16px 26px;
    }
    .wiki-cell-btn {
      background: none;
      border: 0;
      padding: 0;
      text-align: left;
      color: inherit;
      font-size: 0.96rem;
      font-weight: 600;
      cursor: pointer;
      transition: color 0.15s ease;
    }
    .wiki-cell-btn:hover { color: #10b981; }
    body[data-theme="light"] .wiki-cell-btn:hover { color: #059669; }
    .wiki-cell-kind {
      margin-left: 7px;
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.16em;
      color: rgba(237, 237, 237, 0.42);
    }
    body[data-theme="light"] .wiki-cell-kind { color: rgba(17, 17, 17, 0.46); }
    .wiki-cell-sum {
      margin: 4px 0 0;
      font-size: 12.5px;
      line-height: 1.52;
      color: rgba(237, 237, 237, 0.62);
    }
    body[data-theme="light"] .wiki-cell-sum { color: rgba(17, 17, 17, 0.64); }

    .twiddler-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 12px 16px;
      margin: 14px 0 18px;
    }
    .twiddler-input {
      width: 100%;
      max-width: 22rem;
      background: transparent;
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 6px;
      padding: 7px 11px;
      color: inherit;
      font-size: 12px;
      outline: none;
      transition: border-color 0.15s ease;
    }
    .twiddler-input:focus { border-color: #10b981; }
    body[data-theme="light"] .twiddler-input { border-color: rgba(0, 0, 0, 0.2); }
    body[data-theme="light"] .twiddler-input:focus { border-color: #059669; }
    .twiddler-count {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 0.2em;
      color: rgba(237, 237, 237, 0.5);
    }
    body[data-theme="light"] .twiddler-count { color: rgba(17, 17, 17, 0.54); }

    ol.references {
      margin: 0;
      padding-left: 1.6rem;
      font-size: 0.92rem;
      line-height: 1.65;
      color: rgba(237, 237, 237, 0.68);
    }
    body[data-theme="light"] ol.references { color: rgba(17, 17, 17, 0.7); }
    ol.references li {
      margin: 0 0 10px;
      scroll-margin-top: 84px;
      transition: color 0.2s ease;
    }
    ol.references li:target {
      color: #ededed;
    }
    body[data-theme="light"] ol.references li:target {
      color: #111111;
    }
    ol.references a {
      color: #10b981;
      text-decoration: underline;
      text-underline-offset: 2px;
    }
    body[data-theme="light"] ol.references a { color: #059669; }

    .float-popover {
      position: fixed;
      z-index: 80;
      width: min(352px, calc(100vw - 24px));
      background-color: #050505;
      border: 1px solid rgba(255, 255, 255, 0.18);
      border-radius: 8px;
      padding: 13px 15px;
      box-shadow: 0 16px 40px rgba(0, 0, 0, 0.65);
      font-size: 12.5px;
      line-height: 1.56;
      color: rgba(237, 237, 237, 0.82);
    }
    body[data-theme="light"] .float-popover {
      background-color: #ffffff;
      border-color: rgba(0, 0, 0, 0.16);
      box-shadow: 0 14px 34px rgba(0, 0, 0, 0.14);
      color: rgba(17, 17, 17, 0.82);
    }
    .pop-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }
    .pop-kicker {
      font-size: 10px;
      text-transform: uppercase;
      letter-spacing: 0.24em;
      color: #10b981;
    }
    body[data-theme="light"] .pop-kicker { color: #059669; }
    .pop-close {
      background: none;
      border: 0;
      padding: 0 2px;
      color: rgba(237, 237, 237, 0.48);
      cursor: pointer;
      font-size: 14px;
      line-height: 1;
    }
    .pop-close:hover { color: inherit; }
    body[data-theme="light"] .pop-close { color: rgba(17, 17, 17, 0.48); }
    .pop-title {
      margin: 4px 0 6px;
      font-size: 15px;
      font-weight: 600;
      color: #ededed;
    }
    body[data-theme="light"] .pop-title { color: #111111; }
    .pop-body {
      margin: 7px 0 0;
      font-size: 12px;
      color: rgba(237, 237, 237, 0.62);
    }
    body[data-theme="light"] .pop-body { color: rgba(17, 17, 17, 0.64); }
    .pop-links {
      margin-top: 11px;
      padding-top: 9px;
      border-top: 1px solid rgba(255, 255, 255, 0.08);
      display: flex;
      flex-wrap: wrap;
      gap: 8px 14px;
      font-size: 10.5px;
      text-transform: uppercase;
      letter-spacing: 0.16em;
    }
    body[data-theme="light"] .pop-links { border-top-color: rgba(0, 0, 0, 0.08); }
    .pop-links a {
      color: rgba(237, 237, 237, 0.68);
      text-decoration: none;
      transition: color 0.15s ease;
    }
    .pop-links a:hover { color: #10b981; }
    body[data-theme="light"] .pop-links a { color: rgba(17, 17, 17, 0.68); }
    body[data-theme="light"] .pop-links a:hover { color: #059669; }

    .cite-tooltip {
      pointer-events: none;
    }
    .cite-tooltip a {
      color: #10b981;
      text-decoration: underline;
    }

    .frac {
      display: inline-flex;
      flex-direction: column;
      vertical-align: middle;
      text-align: center;
      font-size: 0.88em;
      line-height: 1.15;
      margin: 0 3px;
    }
    .frac-num { border-bottom: 1px solid currentColor; padding: 0 4px 2px; }
    .frac-den { padding: 2px 4px 0; }
    .is-hidden { display: none !important; }
  </style>
</head>
<body data-theme="dark">
  <header class="site-bar" id="site-bar">
    <a class="brand-link" id="brand-link" href="https://gas-lighting.com/" target="_blank" rel="noopener noreferrer">
      <svg id="lotus-sigil" width="20" height="20" viewBox="0 0 100 100" fill="none" stroke="currentColor" stroke-width="2.4" aria-hidden="true"></svg>
      <span>gas-lighting</span>
    </a>
    <nav class="nav-row mono" aria-label="Site">
      <a class="nav-a" data-route="about" href="https://gas-lighting.com/about/" target="_blank" rel="noopener noreferrer">about</a>
      <a class="nav-a" data-route="midi" href="https://gas-lighting.com/midi/" target="_blank" rel="noopener noreferrer">midi</a>
      <a class="nav-a" data-route="gslengine" href="https://gas-lighting.com/gslengine/" target="_blank" rel="noopener noreferrer">gslEngine</a>
      <button type="button" class="theme-btn" id="theme-toggle" aria-label="Toggle light and dark theme">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <circle cx="12" cy="12" r="4"></circle>
          <path d="M12 2v2M12 20v2M4.93 4.93l1.41 1.41M17.66 17.66l1.41 1.41M2 12h2M20 12h2M6.34 17.66l-1.41 1.41M19.07 4.93l-1.41 1.41"></path>
        </svg>
      </button>
    </nav>
  </header>

  <main>
    <section class="prose-col opening">
      <p class="kicker mono">whitepaper · actuarial &amp; constitutional structure · <a class="nav-a" id="nav-wiki-link" href="#wiki-bound" style="letter-spacing:0.18em;">23 wiki bindings</a></p>
      <h1 class="essay-title">Why the 1983 Social Security formula broke, and what actually closes the gap</h1>
      <p class="lead">In April 1983, the bipartisan package signed after Alan Greenspan's commission set Social Security up to pre-fund the Baby Boom and hold at least a one-year contingency reserve. Top-heavy wage growth, pandemic inflation ratchets, and lower birth rates narrowed that cushion toward a Q4 2032 retirement cut. Below are all seven fiscal and political trajectories from 2019 through 2045 plotted on one horizon, with every statutory term, court doctrine, and primary source bound inline.</p>
    </section>

    <section class="wide-col horizon-wrap" id="horizon-stage">
      <div class="canvas-frame">
        <canvas id="horizon-canvas" aria-label="Combined OASDI Trust Fund reserves from 2019 actual to 2045 across seven legislative trajectories"></canvas>
      </div>

      <div class="trace-bar">
        <div class="trace-paths mono" id="path-list" role="group" aria-label="Select trajectory to trace">
          <button type="button" class="path-pick is-traced" data-path="reagan83">1983 scope restored</button>
          <button type="button" class="path-pick" data-path="bargain">bipartisan surtax + cap</button>
          <button type="button" class="path-pick" data-path="panic2032">2032 cliff patch</button>
          <button type="button" class="path-pick" data-path="surtax">12.4% capital + s-corp</button>
          <button type="button" class="path-pick" data-path="wealth">$1.5T wealth levy</button>
          <button type="button" class="path-pick" data-path="defense">15% defense redirect</button>
          <button type="button" class="path-pick" data-path="baseline">current law</button>
        </div>
        <div class="mono" style="font-size:12px; opacity:0.55;" id="year-cursor">2034 · projected</div>
      </div>

      <div class="live-readout mono">
        <span>reserves: <strong class="readout-num" id="ro-reserves">$3.56T (146% of cost)</strong></span>
        <span>treasury offset &#937;<sub>t</sub>: <strong class="readout-num" id="ro-omega">$0B</strong></span>
        <span>base capture: <strong class="readout-num" id="ro-capture">94%</strong></span>
        <span>2045 horizon: <strong class="readout-num" id="ro-end">$5.87T (139% buffer)</strong></span>
      </div>
      <p class="trace-note" id="ro-note">Restoring the 1983 90% taxable wage share alongside a phased +1.75% payroll rate move and Chained CPI indexing keeps annual revenue above scheduled payouts, holds reserves above one full year of cost, and drops Treasury bond redemptions to zero.</p>

      <details class="tune-drawer" id="tune-drawer">
        <summary class="mono">adjust 1983 core parameters +</summary>
        <div class="lever-strip mono">
          <div class="lever-item">
            <div class="lever-head"><span>payroll rate &#916;&#964;</span><span class="lever-val" id="v-tau">+1.75%</span></div>
            <input class="hair-range" id="r-tau" type="range" min="0" max="4.5" step="0.05" value="1.75">
          </div>
          <div class="lever-item">
            <div class="lever-head"><span>taxed wage share</span><span class="lever-val" id="v-cap">90.0%</span></div>
            <input class="hair-range" id="r-cap" type="range" min="82.5" max="100" step="0.5" value="90.0">
          </div>
          <div class="lever-item">
            <div class="lever-head"><span>chained cpi shift</span><span class="lever-val" id="v-cola">-0.28%/yr</span></div>
            <input class="hair-range" id="r-cola" type="range" min="0" max="0.50" step="0.02" value="0.28">
          </div>
          <div class="inline-switches">
            <button type="button" class="text-toggle mono" id="sw-delay"><span class="dot-ind"></span>wait until Q4 2032 cliff to act</button>
            <button type="button" class="text-toggle mono" id="btn-reset-83"><span class="dot-ind"></span>reset to 1983 scope restored</button>
          </div>
        </div>
      </details>
    </section>

    <article class="prose-col essay-body" id="essay-prose">
      <h2>1. The 1983 reserve equation</h2>
      <p>In early 1983, the Old-Age and Survivors Insurance trust fund was months from exhaustion. President Ronald Reagan and House Speaker Tip O'Neill backed the consensus package of the Greenspan Commission, enacted as the Social Security Amendments of 1983 on April 20, 1983<sup class="cite">[<a href="#ref-1">1</a>]</sup>. Rather than running strictly pay-as-you-go month to month, Public Law 98-21 accelerated the combined employer and employee FICA rate to 12.4%, introduced income taxation on up to half of benefits for higher-income retirees with proceeds credited back to OASDI, and scheduled a gradual move in the full retirement age from 65 to 67 so the Baby Boom would compound a multi-trillion-dollar reserve maintaining at least 100% of annual cost<sup class="cite">[<a href="#ref-1">1</a>, <a href="#ref-2">2</a>]</sup>.</p>

      <details class="ns-eq">
        <summary>
          <span class="ns-eq-math math-serif"><i>R<sub>t</sub></i> = <i>R</i><sub><i>t</i>&#8722;1</sub> + (<i>T<sub>t</sub></i> + <i>&#964;</i><sub>ben,<i>t</i></sub> + <i>I<sub>t</sub></i> &#8722; <i>B<sub>t</sub></i>)</span>
          <span class="ns-eq-q mono" aria-label="Explain symbols">?</span>
        </summary>
        <div class="ns-eq-body">
          Annual law of motion for combined OASI and DI reserves invested in non-marketable Treasury obligations.
          <div class="sym-grid mono">
            <span class="sym-key">R<sub>t</sub></span><span>Year-end trust fund reserves ($2,561.3B entering 2026: $2,338.3B OASI + $223.0B DI).</span>
            <span class="sym-key">T<sub>t</sub></span><span>Net FICA and SECA payroll tax contributions (12.4% up to $184,500 in 2026; $1,364.6B projected).</span>
            <span class="sym-key">&#964;<sub>ben,t</sub></span><span>Federal income taxation of Social Security benefits credited back to the trust funds ($61.4B in 2026).</span>
            <span class="sym-key">I<sub>t</sub></span><span>Interest paid on special-issue bonds, R<sub>t&#8722;1</sub> &#183; r<sub>t</sub> ($68.9B in 2025 at a 2.6% effective rate).</span>
            <span class="sym-key">B<sub>t</sub></span><span>Scheduled benefit payments plus 0.4% administrative overhead ($1,696.8B projected in 2026).</span>
          </div>
        </div>
      </details>

      <p>Four structural drifts pulled actual operations outside the 1983 modeling window. First, earnings above the taxable maximum grew far faster than median wages, eroding the taxed share of covered payroll from roughly 90% in 1983 to about 82.5% under the $184,500 cap in 2026<sup class="cite">[<a href="#ref-2">2</a>, <a href="#ref-4">4</a>]</sup>. Second, benefits scale with CPI-W while tax receipts track nominal payroll; the 2022 and 2023 pandemic cost-of-living adjustments (5.9% and 8.7%) permanently ratcheted baseline outlays upward. Third, the total fertility rate fell well below the 2.0 assumption to an ultimate 1.75 in the 2026 Trustees Report, widening the 75-year actuarial deficit to 4.42% of taxable payroll, or $29.3 trillion in open-group present value<sup class="cite">[<a href="#ref-2">2</a>, <a href="#ref-5">5</a>]</sup>.</p>

      <h2>2. The Treasury offset since 2021</h2>
      <p>From 1984 through 2020, tax and interest inflows exceeded benefit checks every year. By statute, the Treasury borrowed those cash surpluses for general government operations and issued special-issue bonds to the trust funds<sup class="cite">[<a href="#ref-3">3</a>]</sup>. When combined OASDI cash flow turned negative in 2021, that mechanism reversed into a continuous Treasury cash offset. Every month that scheduled payouts exceed incoming payroll deposits and semi-annual interest credits, the Treasury redeems special-issue bonds at par by raising external cash from general income taxes or marketable public debt auctions<sup class="cite">[<a href="#ref-3">3</a>, <a href="#ref-4">4</a>]</sup>.</p>

      <details class="ns-eq">
        <summary>
          <span class="ns-eq-math math-serif">&#937;<sub><i>t</i></sub> = max(0, <i>B<sub>t</sub></i> &#8722; (<i>T<sub>t</sub></i> + <i>&#964;</i><sub>ben,<i>t</i></sub> + <i>I<sub>t</sub></i>)) = <i>&#964;</i><sub>gen,<i>t</i></sub> + &#916;<i>D</i><sub>public,<i>t</i></sub></span>
          <span class="ns-eq-q mono" aria-label="Explain symbols">?</span>
        </summary>
        <div class="ns-eq-body">
          Intragovernmental bond redemption requires real cash from the General Fund because prior payroll surpluses were already spent.
          <div class="sym-grid mono">
            <span class="sym-key">&#937;<sub>t</sub></span><span>Annual Treasury cash offset ($160.2B actual in 2025; $203.6B projected in 2026; $376.5B in 2033).</span>
            <span class="sym-key">&#964;<sub>gen,t</sub></span><span>General individual and corporate income tax receipts allocated to honor redeemed trust fund bonds.</span>
            <span class="sym-key">&#916;D<sub>public,t</sub></span><span>New marketable Treasury securities auctioned to public investors to finance the redemption gap.</span>
          </div>
        </div>
      </details>

      <svg class="flow-diagram" viewBox="0 0 640 164" fill="none" aria-label="Statutory flow from payroll taxes into trust fund reserves, bond redemptions, and monthly benefits">
        <line x1="158" y1="82" x2="218" y2="82" stroke="currentColor" stroke-opacity="0.32" stroke-width="1.2" stroke-dasharray="2 3"/>
        <line x1="398" y1="82" x2="466" y2="82" stroke="currentColor" stroke-opacity="0.32" stroke-width="1.2" stroke-dasharray="2 3"/>
        <path d="M 308 112 L 308 144 L 550 144 L 550 112" stroke="#10b981" stroke-opacity="0.8" stroke-width="1.3" stroke-dasharray="3 3"/>

        <rect x="4" y="52" width="152" height="60" rx="6" stroke="currentColor" stroke-opacity="0.22" stroke-width="1"/>
        <text x="80" y="77" text-anchor="middle" fill="currentColor" font-size="13">Payroll &amp; Benefit Tax</text>
        <text x="80" y="96" text-anchor="middle" fill="currentColor" fill-opacity="0.52" class="mono" font-size="11">$1,426B in 2026</text>

        <rect x="220" y="52" width="176" height="60" rx="6" stroke="currentColor" stroke-opacity="0.32" stroke-width="1"/>
        <text x="308" y="77" text-anchor="middle" fill="currentColor" font-size="13">OASDI Trust Funds</text>
        <text x="308" y="96" text-anchor="middle" fill="currentColor" fill-opacity="0.52" class="mono" font-size="11">Rₜ = $2.56T + $67B Iₜ</text>

        <rect x="468" y="52" width="168" height="60" rx="6" stroke="currentColor" stroke-opacity="0.22" stroke-width="1"/>
        <text x="552" y="77" text-anchor="middle" fill="currentColor" font-size="13">Scheduled Outflows</text>
        <text x="552" y="96" text-anchor="middle" fill="currentColor" fill-opacity="0.52" class="mono" font-size="11">$1,697B in 2026</text>

        <text x="430" y="136" text-anchor="middle" fill="#10b981" class="mono" font-size="11">offset &#937;ₜ ($204B redeemed via general tax + public debt)</text>
      </svg>

      <div class="ledger-wrap">
        <table class="ledger mono">
          <thead>
            <tr>
              <th>Year</th>
              <th>Tax In</th>
              <th>Interest Iₜ</th>
              <th>Total Cost</th>
              <th>Net / Offset</th>
              <th>End Reserves</th>
            </tr>
          </thead>
          <tbody>
            <tr><td>2019</td><td>$981.0B</td><td>$80.8B</td><td>$1,059.3B</td><td class="pos-num">+$2.5B</td><td>$2,897.4B</td></tr>
            <tr><td>2020</td><td>$1,042.0B</td><td>$76.1B</td><td>$1,107.2B</td><td class="pos-num">+$10.9B</td><td>$2,908.3B</td></tr>
            <tr><td>2021</td><td>$1,018.2B</td><td>$70.1B</td><td>$1,144.6B</td><td>-$56.3B</td><td>$2,852.0B</td></tr>
            <tr><td>2022</td><td>$1,155.4B</td><td>$66.4B</td><td>$1,243.9B</td><td>-$22.1B</td><td>$2,829.9B</td></tr>
            <tr><td>2023</td><td>$1,283.8B</td><td>$66.9B</td><td>$1,392.1B</td><td>-$41.4B</td><td>$2,788.5B</td></tr>
            <tr><td>2024</td><td>$1,348.6B</td><td>$69.1B</td><td>$1,484.8B</td><td>-$67.0B</td><td>$2,721.5B</td></tr>
            <tr><td>2025</td><td>$1,380.4B</td><td>$68.9B</td><td>$1,609.5B</td><td>-$160.2B</td><td>$2,561.3B</td></tr>
            <tr><td>2026 est.</td><td>$1,426.2B</td><td>$67.0B</td><td>$1,696.8B</td><td>-$203.6B</td><td>$2,357.7B</td></tr>
          </tbody>
        </table>
      </div>

      <p>Once <i>R<sub>t</sub></i> reaches zero, interest <i>I<sub>t</sub></i> and the redemption offset &#937;<sub><i>t</i></sub> vanish together. Because the trust funds hold no statutory borrowing authority, benefit disbursements automatically drop to incoming non-interest tax revenue. Under the intermediate assumptions of the 2026 Trustees Report, OASI hits zero in Q4 2032 (forcing an automatic 22% retirement cut to 78% payable), and hypothetically combined OASDI reserves hit zero in Q3 2034 (a 17% cut to 83% payable)<sup class="cite">[<a href="#ref-2">2</a>, <a href="#ref-4">4</a>]</sup>.</p>

      <h2>3. Restoring the 1983 scope</h2>
      <p>Closing the entire 75-year shortfall with the payroll tax rate alone would require an immediate 4.25 percentage point hike (from 12.40% to 16.65%), while cutting benefits alone would require an immediate 25.2% reduction across current and future beneficiaries<sup class="cite">[<a href="#ref-2">2</a>]</sup>. Restoring the missing scope variables from the 1983 design avoids both extremes and locks &#937;<sub><i>t</i></sub> = 0.</p>

      <details class="ns-eq">
        <summary>
          <span class="ns-eq-math math-serif">[(0.124 + &#916;<i>&#964;</i>) &#183; <i>W</i><sub>90%</sub>] + <i>&#964;</i><sub>ben,<i>t</i></sub> + <i>I<sub>t</sub></i> = <i>B<sub>t</sub></i> &#183; <span class="frac"><span class="frac-num">CPI<sub>chained</sub></span><span class="frac-den">CPI-W</span></span></span>
          <span class="ns-eq-q mono" aria-label="Explain symbols">?</span>
        </summary>
        <div class="ns-eq-body">
          Self-financing equilibrium preserving a one-year contingency reserve (R<sub>t&#8722;1</sub> / B'<sub>t</sub> &#8805; 100%) without general-fund borrowing.
          <div class="sym-grid mono">
            <span class="sym-key">W<sub>90%</sub></span><span>Restoring the taxable wage base to cover 90% of national earnings (or re-applying FICA above $400,000), closing 50% to 70% of the gap.</span>
            <span class="sym-key">&#916;&#964;</span><span>Phased +1.5% to +2.0% combined payroll rate move (+0.75 to +1.0 points each on workers and employers).</span>
            <span class="sym-key">CPI<sub>chained</sub></span><span>Substitution-adjusted COLA index (~0.25% to 0.30%/yr below CPI-W), preventing supply-shock inflation ratchets.</span>
          </div>
        </div>
      </details>

      <p>Switching annual benefit indexing to Chained CPI while restoring the 90% covered wage share and phasing in a modest payroll rate adjustment keeps annual dedicated inflows ahead of scheduled outlays throughout the 2030s and 2040s<sup class="cite">[<a href="#ref-5">5</a>, <a href="#ref-6">6</a>]</sup>.</p>

      <h2>4. Political shortcuts and cross-border constraints</h2>
      <p>Legislative proposals rarely follow clean actuarial lines. Each of the four mechanisms below binds directly into the horizon model: adjust its sliders or legal and enforcement logic inline to test how it alters reserve depletion, general-fund exposure, and cross-border tax leakage.</p>

      <div class="notes-dock mono" id="notes-dock" aria-live="polite">
        <div class="dock-metrics">
          <span>active: <strong class="readout-num" id="dk-label">1983 scope restored</strong></span>
          <span>2045: <strong class="readout-num" id="dk-end">$5.87T</strong></span>
          <span>2034 &#937;<sub>t</sub>: <strong class="readout-num" id="dk-omg">$0B</strong></span>
          <span>capture: <strong class="readout-num" id="dk-cap">94%</strong></span>
        </div>
        <button type="button" class="dock-jump mono" id="btn-scroll-top">horizon plot &#8593;</button>
      </div>

      <div class="outcome-entry is-zero-entry" data-entry="wealth">
        <div class="outcome-head">
          <button type="button" class="outcome-title-btn" data-load="wealth">1. One-time wealth and unrealized capital-gains levies</button>
          <span class="outcome-stat zero-stat mono" id="st-wealth">preset: spikes 2027 · depletes 2038</span>
        </div>
        <p>A single capital levy on high-net-worth unrealized assets creates a one-off jump in reserves, then slides down the exact same negative cash-flow slope because annual benefit outlays still exceed baseline payroll receipts. Taxing purely unrealized appreciation also invites direct-tax apportionment challenges under Article I, Section 9 and the Sixteenth Amendment that the Supreme Court left unresolved in Moore v. United States, alongside private-asset valuation and liquidity discounts<sup class="cite">[<a href="#ref-7">7</a>]</sup>.</p>
        <div class="note-controls mono">
          <div class="note-slider-row">
            <span>2027 capital levy</span>
            <input class="hair-range" id="r-wealth" type="range" min="0" max="2500" step="100" value="0" aria-label="2027 one-time wealth levy in billions">
            <span class="lever-val" id="v-wealth">$0B</span>
          </div>
          <div class="note-toggles">
            <button type="button" class="text-toggle is-risk mono" id="sw-moore"><span class="dot-ind"></span>16th Amendment strike-down (voids 70% unrealized share in 2029)</button>
            <button type="button" class="text-toggle is-risk mono" id="sw-haircut"><span class="dot-ind"></span>illiquid private-asset discount (-22%)</button>
          </div>
          <div class="note-verdict" id="vd-wealth">levy inactive ($0B) · click heading or drag slider to test a one-time capital injection.</div>
        </div>
      </div>

      <div class="outcome-entry is-zero-entry" data-entry="defense">
        <div class="outcome-head">
          <button type="button" class="outcome-title-btn" data-load="defense">2. Discretionary defense reallocations and general-fund transfers</button>
          <span class="outcome-stat zero-stat mono" id="st-defense">preset: breaks ring-fence · depletes 2038</span>
        </div>
        <p>Base FY 2026 discretionary defense appropriations total $838.5 billion<sup class="cite">[<a href="#ref-8">8</a>]</sup>. Diverting 15% (~$126 billion/yr initially) covers barely a third of the mid-2030s annual OASDI cash deficit, trading national security appropriations for four extra years of solvency while dismantling the 1983 contributory ring-fence and turning Social Security into a general-revenue competitor.</p>
        <div class="note-controls mono">
          <div class="note-slider-row">
            <span>FY26 defense redirect</span>
            <input class="hair-range" id="r-defense" type="range" min="0" max="30" step="1" value="0" aria-label="Percentage of discretionary defense budget redirected">
            <span class="lever-val" id="v-defense">0% ($0B/yr)</span>
          </div>
          <div class="note-toggles">
            <button type="button" class="text-toggle is-risk mono" id="sw-gf"><span class="dot-ind"></span>uncapped general-fund debt backstop (waives 1983 ring-fence at R<sub>t</sub> = 0)</button>
          </div>
          <div class="note-verdict" id="vd-defense">ring-fence intact · 0% defense transfer · $0.00T general-fund subsidy through 2045.</div>
        </div>
      </div>

      <div class="outcome-entry" data-entry="surtax">
        <div class="outcome-head">
          <button type="button" class="outcome-title-btn" data-load="surtax">3. Realized capital-income and S-corp pass-through surtaxes above $400,000</button>
          <span class="outcome-stat mono" id="st-surtax">closes ~32% to 48% of 75-yr gap</span>
        </div>
        <p>Applying a dedicated 12.4% OASDI surtax to realized net investment income above an unindexed $400,000 threshold (scored by the Office of the Chief Actuary under Provision F11 at 1.23% of taxable payroll) and closing the active S corporation and partnership distribution loophole (Provision F12, up to 0.52% to 0.92% of payroll) yields recurring high-earner revenue without taxing unrealized paper gains<sup class="cite">[<a href="#ref-6">6</a>, <a href="#ref-10">10</a>]</sup>. Because capital realizations contract 28% to 35% in equity downturns, it stabilizes best when paired with wage-base restoration (<button type="button" class="outcome-title-btn" style="font-size:inherit; color:#10b981;" data-load="bargain">load the combined bipartisan bargain</button>).</p>
        <div class="note-controls mono">
          <div class="note-slider-row">
            <span>realized NIIT surtax &gt;$400k</span>
            <input class="hair-range" id="r-surtax" type="range" min="0" max="12.4" step="0.2" value="0.0" aria-label="Realized Net Investment Income surtax rate above 400k">
            <span class="lever-val" id="v-surtax">0.0%</span>
          </div>
          <div class="note-toggles">
            <button type="button" class="text-toggle mono" id="sw-scorp"><span class="dot-ind"></span>close S-corp &amp; partnership SECA pass-through loophole (+0.52% payroll)</button>
            <button type="button" class="text-toggle is-on mono" id="sw-cycle"><span class="dot-ind"></span>cyclical capital-gains recessions (-28% trough shocks)</button>
          </div>
          <div class="note-verdict" id="vd-surtax">0.0% capital surtax · S-corp loophole open · $0.00T cumulative high-earner non-payroll yield.</div>
        </div>
      </div>

      <div class="outcome-entry" data-entry="bargain">
        <div class="outcome-head">
          <button type="button" class="outcome-title-btn" data-load="bargain">4. Jurisdictional arbitrage, foreign blockers, and 30% FATCA enforcement</button>
          <span class="outcome-stat mono" id="st-fatca">94% enforced capture vs. 72% unguarded</span>
        </div>
        <p>Uncapped wage taxes and high-earner investment surtaxes create strong incentives to route passive and pass-through returns through offshore blocker corporations in zero-tax jurisdictions, eroding roughly 28% of incremental revenue when left unguarded. Pairing source-level realization look-through rules with statutory 30% gross border withholding under FATCA Chapter 4 on non-compliant foreign financial institutions locks in the domestic revenue base<sup class="cite">[<a href="#ref-9">9</a>, <a href="#ref-10">10</a>]</sup>.</p>
        <div class="note-controls mono">
          <div class="note-toggles">
            <button type="button" class="text-toggle is-risk is-on mono" id="sw-blockers"><span class="dot-ind"></span>Cayman / BVI blocker arbitrage (-28% unguarded base erosion)</button>
            <button type="button" class="text-toggle is-on mono" id="sw-fatca"><span class="dot-ind"></span>30% FATCA Chapter 4 border withholding (+14% recovery)</button>
            <button type="button" class="text-toggle is-on mono" id="sw-source"><span class="dot-ind"></span>source-level realization &amp; CFC attribution (+8% recovery)</button>
          </div>
          <div class="note-verdict" id="vd-fatca">effective high-earner base capture: 94% (6% residual friction) · enforcement active across wage cap, wealth, and surtax levers.</div>
        </div>
      </div>

      <details class="wiki-ledger" id="wiki-bound">
        <summary class="mono">
          <span>gas-lighting / wiki · <span id="wiki-total-count">23</span> bound terms</span>
          <span id="wiki-open-hint">inspect definitions +</span>
        </summary>
        <div class="twiddler-bar">
          <input type="search" class="twiddler-input mono" id="wiki-filter" placeholder="filter wiki: term, person, statute, or case" aria-label="Filter bound wiki terms">
          <span class="twiddler-count mono" id="wiki-shown-count">23 of 23</span>
        </div>
        <div class="wiki-grid" id="wiki-grid"></div>
      </details>

      <h2 id="references-heading">References</h2>
      <div class="twiddler-bar">
        <input type="search" class="twiddler-input mono" id="ref-filter" placeholder="filter: author, year, statute, or number" aria-label="Filter references">
        <span class="twiddler-count mono" id="ref-count" aria-live="polite">10 of 10</span>
      </div>
      <ol class="references" id="ref-list">
        <li id="ref-1" value="1">Social Security Amendments of 1983, Pub. L. No. 98-21, 97 Stat. 65 (enacted Apr. 20, 1983), implementing the consensus recommendations of the <i>Report of the National Commission on Social Security Reform</i> (Alan Greenspan, Chair, Jan. 1983).</li>
        <li id="ref-2" value="2">Board of Trustees, Federal Old-Age and Survivors Insurance and Federal Disability Insurance Trust Funds (June 9, 2026). <i>The 2026 Annual Report of the Board of Trustees</i>, Section II.A: Highlights. <a href="https://www.ssa.gov/oact/tr/2026/II_A_highlights.html" target="_blank" rel="noopener noreferrer">ssa.gov/oact/tr/2026/II_A_highlights.html</a></li>
        <li id="ref-3" value="3">Board of Trustees, OASDI (June 9, 2026). <i>2026 OASDI Trustees Report</i>, Section II.B: Trust Fund Financial Operations in 2025 ($2,561.3B combined reserves; 2.6% effective interest yield; 0.4% administrative share). <a href="https://www.ssa.gov/oact/tr/2026/II_B_cyoper.html" target="_blank" rel="noopener noreferrer">ssa.gov/oact/tr/2026/II_B_cyoper.html</a></li>
        <li id="ref-4" value="4">Board of Trustees, OASDI (June 9, 2026). <i>2026 OASDI Trustees Report</i>, Section IV.A: Short-Range Estimates, Tables IV.A1, IV.A2, and IV.A3 (2019 to 2035 cash operations, Q4 2032 OASI depletion, Q3 2034 combined OASDI depletion). <a href="https://www.ssa.gov/oact/tr/2026/IV_A_SRest.html" target="_blank" rel="noopener noreferrer">ssa.gov/oact/tr/2026/IV_A_SRest.html</a></li>
        <li id="ref-5" value="5">Social Security and Medicare Boards of Trustees (June 2026). <i>A Summary of the 2026 Annual Reports</i> (4.42% 75-year actuarial payroll deficit; $29.3T open-group unfunded obligation; 1.75 ultimate total fertility rate). <a href="https://www.ssa.gov/oact/TRSUM/tr26summary.pdf" target="_blank" rel="noopener noreferrer">ssa.gov/oact/TRSUM/tr26summary.pdf</a></li>
        <li id="ref-6" value="6">Office of the Chief Actuary, Social Security Administration. <i>Summary Measures and Graphs for Individual Provisions: Expanding Coverage or Additional Tax Revenues</i> (Provision F11: 12.4% Net Investment Income tax above unindexed $400,000 MAGI; Provision F12: SECA pass-through parity). <a href="https://www.ssa.gov/OACT/solvency/provisions_tr2025/coverage_summary.pdf" target="_blank" rel="noopener noreferrer">ssa.gov/OACT/solvency/provisions_tr2025/coverage_summary.pdf</a></li>
        <li id="ref-7" value="7">Supreme Court of the United States (June 20, 2024). <i>Moore v. United States</i>, 602 U.S. 572, No. 22-800 (upholding attribution of entity-realized income under the Mandatory Repatriation Tax while leaving direct-tax apportionment challenges to purely unrealized appreciation unresolved). <a href="https://www.supremecourt.gov/opinions/23pdf/22-800_jg6o.pdf" target="_blank" rel="noopener noreferrer">supremecourt.gov/opinions/23pdf/22-800_jg6o.pdf</a></li>
        <li id="ref-8" value="8">U.S. Senate Committee on Appropriations (2026). <i>FY 2026 Department of Defense Appropriations Bill, Conferenced Summary</i> ($838.5B base discretionary defense spending). <a href="https://www.appropriations.senate.gov/download/fy26-defense-bill-summary-conferenced" target="_blank" rel="noopener noreferrer">appropriations.senate.gov/download/fy26-defense-bill-summary-conferenced</a></li>
        <li id="ref-9" value="9">Internal Revenue Code Chapter 4, 26 U.S.C. 1471 to 1474 (<i>Foreign Account Tax Compliance Act</i>, statutory 30% gross withholding on withholdable U.S.-source payments to non-participating FFIs and NFFEs); operational analysis via RSM US. <a href="https://www.rsmus.com/insights/services/business-tax/managing-competing-operational-risks-under-crs-and-fatca" target="_blank" rel="noopener noreferrer">rsmus.com/insights/services/business-tax/managing-competing-operational-risks-under-crs-and-fatca</a></li>
        <li id="ref-10" value="10">KPMG Tax Practice (2026). <i>Looming Social Security Reform Could Reshape Client Tax Planning</i> (evaluation of Net Investment Income and S-corporation pass-through OASDI proposals above $400,000). <a href="https://kpmg.com/kpmg-us/content/dam/kpmg/pdf/2026/looming-social-security-reform-could-reshape-client-tax-planning.pdf" target="_blank" rel="noopener noreferrer">kpmg.com/kpmg-us/content/dam/kpmg/pdf/2026/looming-social-security-reform-could-reshape-client-tax-planning.pdf</a></li>
      </ol>
    </article>
  </main>

  <div class="float-popover is-hidden" id="wiki-popover" role="dialog" aria-label="Wiki term definition">
    <div class="pop-head">
      <span class="pop-kicker mono" id="wp-kind">standard term</span>
      <button type="button" class="pop-close mono" id="wp-close" aria-label="Close wiki card">&#215;</button>
    </div>
    <div class="pop-title" id="wp-title"></div>
    <div id="wp-summary"></div>
    <div class="pop-body" id="wp-body"></div>
    <div class="pop-links mono" id="wp-links"></div>
  </div>

  <div class="float-popover cite-tooltip is-hidden" id="cite-popover" role="tooltip">
    <span class="mono" style="color:#10b981; margin-right:6px;" id="cp-num">[1]</span>
    <span id="cp-html"></span>
  </div>

  <script>
    (function () {
      var sigil = document.getElementById('lotus-sigil');
      if (sigil) {
        var r = 41 / 3;
        var pts = [[50, 50]];
        for (var k = 0; k < 6; k += 1) {
          var a1 = (k * 60) * Math.PI / 180;
          pts.push([50 + r * Math.cos(a1), 50 + r * Math.sin(a1)]);
          pts.push([50 + 2 * r * Math.cos(a1), 50 + 2 * r * Math.sin(a1)]);
          var a2 = (k * 60 + 30) * Math.PI / 180;
          pts.push([50 + Math.sqrt(3) * r * Math.cos(a2), 50 + Math.sqrt(3) * r * Math.sin(a2)]);
        }
        for (var c = 0; c < pts.length; c += 1) {
          var circ = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
          circ.setAttribute('cx', pts[c][0].toFixed(2));
          circ.setAttribute('cy', pts[c][1].toFixed(2));
          circ.setAttribute('r', r.toFixed(2));
          sigil.appendChild(circ);
        }
      }

      var params = new URLSearchParams(window.location.search);
      var docEl = document.documentElement;
      var nextEmbed = docEl.getAttribute('data-nextui-embed') === '1';
      var isEmbed = params.get('embed') === '1' || nextEmbed;
      if (isEmbed) {
        var bar = document.getElementById('site-bar');
        if (bar) bar.classList.add('is-hidden');
      }
      var host = window.location.hostname || '';
      var pName = window.location.pathname || '';
      if (!host && nextEmbed) {
        try {
          host = window.parent.location.hostname || '';
          pName = window.parent.location.pathname || '';
        } catch (e) {}
      }
      var attrBase = docEl.getAttribute('data-base-path');
      var onLiveSite = (host.indexOf('gas-lighting.com') !== -1 || host.indexOf('localhost') !== -1 || host.indexOf('127.0.0.1') !== -1 || pName.indexOf('/nextui/') !== -1 || isEmbed);
      var sitePrefix = (attrBase !== null && attrBase !== '') ? attrBase : (pName.indexOf('/nextui/') !== -1 ? '/nextui' : '');
      if (onLiveSite) {
        var bLink = document.getElementById('brand-link');
        if (bLink) { bLink.href = sitePrefix + '/'; bLink.removeAttribute('target'); }
        var navs = document.querySelectorAll('[data-route]');
        for (var n = 0; n < navs.length; n += 1) {
          navs[n].href = sitePrefix + '/' + navs[n].getAttribute('data-route') + '/';
          navs[n].removeAttribute('target');
        }
      }
      var wNav = document.getElementById('nav-wiki-link');
      if (wNav) {
        wNav.addEventListener('click', function () {
          var det = document.getElementById('wiki-bound');
          if (det) det.open = true;
        });
      }

      var WIKI_TERMS = [
        {
          slug: 'treasury-cash-offset',
          title: 'Treasury cash offset',
          kind: 'original',
          summary: 'The monthly external cash Treasury must raise from general taxes or new public debt auctions to redeem special-issue trust fund bonds whenever Social Security payouts exceed tax and interest inflows.',
          site: '/oasdi-solvency',
          aliases: ['redemption offset'],
          caseSensitive: false,
          body: 'Defined on this page as Omega_t = max(0, B_t - (T_t + tau_ben,t + I_t)). Combined OASDI crossed into positive Omega_t in 2021 ($56.3B), reaching $160.2B in 2025 and an estimated $203.6B in 2026.'
        },
        {
          slug: 'social-security-amendments-of-1983',
          title: 'Social Security Amendments of 1983',
          kind: 'standard',
          summary: 'Bipartisan federal statute (Public Law 98-21, signed April 20, 1983) that accelerated the 12.4% FICA payroll rate, taxed higher-tier benefits, and phased the full retirement age from 65 to 67.',
          wikipedia: 'Social Security (United States)#1983_amendments',
          site: '/oasdi-solvency',
          aliases: ['Public Law 98-21', 'P.L. 98-21'],
          caseSensitive: false,
          body: 'Engineered to pre-fund the Baby Boom retirement wave and hold a contingency Trust Fund Ratio of at least 100% of annual program cost.'
        },
        {
          slug: 'greenspan-commission',
          title: 'Greenspan Commission',
          kind: 'standard',
          summary: 'The 1981 to 1983 National Commission on Social Security Reform chaired by Alan Greenspan whose consensus report averted the 1983 OASI cash reserve exhaustion.',
          wikipedia: 'Greenspan Commission',
          aliases: ['National Commission on Social Security Reform'],
          caseSensitive: false,
          body: 'Appointed jointly by President Ronald Reagan, Senate Majority Leader Howard Baker, and House Speaker Tip O\'Neill; reported in January 1983.'
        },
        {
          slug: 'alan-greenspan',
          title: 'Alan Greenspan',
          kind: 'standard',
          summary: 'American economist who chaired the 1981 to 1983 National Commission on Social Security Reform and later served as Chair of the Federal Reserve from 1987 to 2006.',
          wikipedia: 'Alan Greenspan',
          aliases: [],
          caseSensitive: false,
          body: 'Brokered the January 1983 revenue-and-age compromise between Reagan administration negotiators and House Democratic leadership.'
        },
        {
          slug: 'ronald-reagan',
          title: 'Ronald Reagan',
          kind: 'standard',
          summary: 'Fortieth President of the United States (1981 to 1989), who appointed the Greenspan Commission and signed Public Law 98-21 into law on April 20, 1983.',
          wikipedia: 'Ronald Reagan',
          aliases: [],
          caseSensitive: false,
          body: 'Backed the bipartisan 1983 solvency compromise pairing accelerated FICA payroll rates with benefit taxation and a gradual full retirement age increase.'
        },
        {
          slug: 'tip-oneill',
          title: 'Tip O\'Neill',
          kind: 'standard',
          summary: 'Speaker of the United States House of Representatives (1977 to 1987) who negotiated the 1983 bipartisan Social Security solvency package with Ronald Reagan.',
          wikipedia: 'Tip O\'Neill',
          aliases: ['Thomas P. O\'Neill Jr.'],
          caseSensitive: false,
          body: 'Secured House passage of the gradual 65-to-67 retirement age schedule paired with payroll tax acceleration and high-income benefit taxation.'
        },
        {
          slug: 'oasdi',
          title: 'OASDI',
          kind: 'standard',
          summary: 'Old-Age, Survivors, and Disability Insurance: the combined federal retirement and disability trust funds commonly known as Social Security.',
          wikipedia: 'Social Security Trust Fund',
          aliases: ['Old-Age and Survivors Insurance', 'OASI'],
          caseSensitive: true,
          body: 'Comprises two legally separate accounts at the U.S. Treasury: OASI ($2,338.3B reserves entering 2026; Q4 2032 depletion baseline) and DI ($223.0B reserves entering 2026).'
        },
        {
          slug: 'fica',
          title: 'FICA',
          kind: 'standard',
          summary: 'Federal Insurance Contributions Act payroll tax (26 U.S.C. Chapter 21) imposing a combined 12.4% OASDI rate split evenly between workers and employers up to the annual wage cap.',
          wikipedia: 'Federal Insurance Contributions Act',
          aliases: ['Federal Insurance Contributions Act', 'SECA'],
          caseSensitive: true,
          body: 'Self-employed workers pay the equivalent 12.4% combined OASDI rate under the Self-Employment Contributions Act (SECA).'
        },
        {
          slug: 'taxable-maximum',
          title: 'Taxable maximum',
          kind: 'standard',
          summary: 'The annual covered earnings cap above which wages are exempt from the 12.4% OASDI payroll tax ($184,500 in 2026).',
          wikipedia: 'Social Security Wage Base',
          aliases: ['Social Security Wage Base', 'taxable wage base'],
          caseSensitive: false,
          body: 'Captured roughly 90% of covered national wages in 1983; unequal top-end wage growth eroded that share to roughly 82.5% by 2026.'
        },
        {
          slug: 'special-issue-bonds',
          title: 'Special-issue bonds',
          kind: 'standard',
          summary: 'Non-marketable interest-bearing U.S. Treasury securities issued exclusively to federal trust funds and redeemable at par whenever benefit outlays exceed tax inflows.',
          wikipedia: 'United States Treasury security',
          aliases: ['non-marketable Treasury obligations'],
          caseSensitive: false,
          body: 'Backed by the full faith and credit of the United States; earned a 2.6% effective interest yield across the combined OASDI portfolio in 2025 ($68.9B).'
        },
        {
          slug: 'pay-as-you-go',
          title: 'Pay-as-you-go',
          kind: 'standard',
          summary: 'Social insurance financing structure in which current workers\' payroll contributions fund current beneficiaries\' monthly checks rather than individual investment accounts.',
          wikipedia: 'Pay as you go (social program financing)',
          aliases: ['PAYGO'],
          caseSensitive: false,
          body: 'The 1983 reform modified pure pay-as-you-go financing by adding a demographic reserve buffer intended to stay at or above 100% of one year\'s cost.'
        },
        {
          slug: 'cpi-w',
          title: 'CPI-W',
          kind: 'standard',
          summary: 'Consumer Price Index for Urban Wage Earners and Clerical Workers: the Bureau of Labor Statistics price index used since 1975 to compute annual Social Security COLAs.',
          wikipedia: 'Consumer price index in the United States#CPI_for_urban_wage_earners_and_clerical_workers_(CPI-W)',
          aliases: ['Consumer Price Index for Urban Wage Earners and Clerical Workers'],
          caseSensitive: true,
          body: 'Tracks urban hourly and clerical households (~29% to 30% of the U.S. population) without upper-level monthly consumer substitution weighting.'
        },
        {
          slug: 'chained-cpi',
          title: 'Chained CPI',
          kind: 'standard',
          summary: 'Chained Consumer Price Index for All Urban Consumers (C-CPI-U), accounting for consumer substitution across item categories and growing roughly 0.25 to 0.30 percentage points per year slower than CPI-W.',
          wikipedia: 'United States Chained Consumer Price Index',
          aliases: ['C-CPI-U'],
          caseSensitive: false,
          body: 'Used since 2018 to index federal individual income tax brackets; dampens permanent benefit ratchets after one-time supply-side inflation spikes.'
        },
        {
          slug: 'cost-of-living-adjustment',
          title: 'Cost-of-living adjustment',
          kind: 'standard',
          summary: 'Automatic annual percentage increase in Social Security benefits tied to third-quarter consumer price inflation.',
          wikipedia: 'Cost-of-living index',
          aliases: ['cost-of-living adjustments', 'COLA'],
          caseSensitive: false,
          body: 'Post-pandemic inflation triggered consecutive 5.9% (2022) and 8.7% (2023) adjustments, permanently elevating nominal benefit baselines.'
        },
        {
          slug: 'total-fertility-rate',
          title: 'Total fertility rate',
          kind: 'standard',
          summary: 'Average lifetime births per woman across childbearing years; revised down to an ultimate 1.75 in the 2026 OASDI Trustees Report.',
          wikipedia: 'Total fertility rate',
          aliases: [],
          caseSensitive: false,
          body: 'Below-replacement fertility reduces future covered worker cohorts relative to retired beneficiaries, widening the 75-year PAYGO cost rate.'
        },
        {
          slug: 'office-of-the-chief-actuary',
          title: 'Office of the Chief Actuary',
          kind: 'standard',
          summary: 'Independent actuarial office within the Social Security Administration that produces the annual Trustees Report projections and scores congressional solvency provisions.',
          wikipedia: 'Social Security Administration',
          aliases: ['OCACT'],
          caseSensitive: false,
          body: 'Publishes standardized 75-year actuarial valuations for individual reform options, including Net Investment Income (F11) and pass-through SECA (F12) provisions.'
        },
        {
          slug: 'sixteenth-amendment',
          title: 'Sixteenth Amendment',
          kind: 'standard',
          summary: 'Constitutional amendment ratified in 1913 authorizing Congress to lay and collect taxes on incomes, from whatever source derived, without population apportionment among the states.',
          wikipedia: 'Sixteenth Amendment to the United States Constitution',
          aliases: ['16th Amendment'],
          caseSensitive: false,
          body: 'Enacted to supersede Pollock v. Farmers\' Loan & Trust Co. (1895) for realized incomes while leaving pure property and wealth taxes subject to Article I apportionment.'
        },
        {
          slug: 'direct-tax-apportionment',
          title: 'Direct-tax apportionment',
          kind: 'standard',
          summary: 'Constitutional rule under Article I, Section 9, Clause 4 requiring any federal direct tax on property or net wealth to be apportioned among states strictly by census population.',
          wikipedia: 'Direct tax',
          aliases: ['Article I, Section 9'],
          caseSensitive: false,
          body: 'Because wealth is concentrated unevenly across states, census apportionment makes an unapportioned federal wealth or unrealized-asset levy constitutionally vulnerable unless upheld as realized income.'
        },
        {
          slug: 'moore-v-united-states',
          title: 'Moore v. United States',
          kind: 'standard',
          summary: 'June 2024 U.S. Supreme Court decision (602 U.S. 572) upholding Congress\'s power to attribute an entity\'s realized undistributed income to shareholders while explicitly leaving pure wealth or unrealized-gain taxes open.',
          wikipedia: 'Moore v. United States (2024)',
          aliases: [],
          caseSensitive: false,
          body: 'Four justices (concurring and dissenting) stated realization is constitutionally required under the Sixteenth Amendment, signaling acute litigation risk for standalone unrealized-appreciation levies.'
        },
        {
          slug: 'net-investment-income-tax',
          title: 'Net investment income',
          kind: 'standard',
          summary: 'Taxable capital gains, dividends, interest, annuities, royalties, and passive rents currently subject to the 3.8% IRC Section 1411 surtax above unindexed statutory thresholds.',
          wikipedia: 'Affordable Care Act tax provisions',
          aliases: ['Net Investment Income Tax', 'NIIT'],
          caseSensitive: false,
          body: 'SSA OCACT Provision F11 scores applying a 12.4% dedicated OASDI tax to Net Investment Income above unindexed $400,000 MAGI at 1.23% of taxable payroll.'
        },
        {
          slug: 's-corporation',
          title: 'S corporation',
          kind: 'standard',
          summary: 'Closely held Subchapter S pass-through corporation whose non-wage shareholder profit distributions are exempt from the 12.4% FICA and SECA payroll taxes.',
          wikipedia: 'S corporation',
          aliases: ['S-corp'],
          caseSensitive: false,
          body: 'High-earning professionals and owners frequently split compensation between modest W-2 salary and FICA-exempt Schedule K-1 distributions; OCACT Provision F12 closes this exemption above $400,000.'
        },
        {
          slug: 'blocker-corporation',
          title: 'Blocker corporations',
          kind: 'standard',
          summary: 'Offshore C-corporations interposed in zero-tax jurisdictions such as the Cayman Islands or British Virgin Islands to trap, defer, or recharacterize U.S.-connected investment flows.',
          wikipedia: 'Tax haven',
          aliases: ['blocker corporation', 'foreign blockers'],
          caseSensitive: false,
          body: 'Without source-level attribution and gross border withholding, offshore blockers erode roughly a quarter of incremental high-earner capital and pass-through tax yields.'
        },
        {
          slug: 'fatca',
          title: 'FATCA',
          kind: 'standard',
          summary: 'Foreign Account Tax Compliance Act (26 U.S.C. Chapter 4): federal cross-border enforcement regime imposing 30% gross withholding on withholdable U.S.-source payments to non-compliant foreign institutions.',
          wikipedia: 'Foreign Account Tax Compliance Act',
          aliases: ['Foreign Account Tax Compliance Act', 'Chapter 4'],
          caseSensitive: true,
          body: 'Enacted in 2010 (26 U.S.C. 1471 to 1474); extends withholding to dividend equivalents and non-participating foreign financial institutions and passive foreign entities.'
        }
      ];

      function escapeRegExp(str) {
        return str.replace(/[.*+?^${}()|[\]\\]/g, '\\$&');
      }
      function escapeAttr(str) {
        return str.replace(/&/g, '&amp;').replace(/"/g, '&quot;').replace(/</g, '&lt;');
      }
      function wikiUrlFor(slug) {
        var wikiBase = (attrBase !== null) ? sitePrefix : (sitePrefix || '/nextui');
        return onLiveSite ? (wikiBase + '/wiki/' + slug + '/') : ('https://gas-lighting.com/nextui/wiki/' + slug + '/');
      }
      function wikipediaHref(title) {
        return 'https://en.wikipedia.org/wiki/' + encodeURI(title.replace(/ /g, '_'));
      }

      function bindWikiTermsInArticle() {
        var root = document.querySelector('main');
        if (!root) return;
        var candidates = WIKI_TERMS.map(function (t) {
          var spellings = [t.title].concat(t.aliases || []).filter(Boolean).sort(function (a, b) {
            return b.length - a.length;
          });
          var pat = new RegExp(
            '(^|[^A-Za-z0-9_])(' + spellings.map(escapeRegExp).join('|') + ')(e?s)?(?![A-Za-z0-9_])',
            t.caseSensitive ? '' : 'i'
          );
          return { term: t, longest: spellings[0] ? spellings[0].length : 0, pattern: pat };
        }).sort(function (a, b) { return b.longest - a.longest; });

        var BLOCKED = {
          A: 1, BUTTON: 1, CODE: 1, PRE: 1, SUP: 1, KBD: 1, SCRIPT: 1, STYLE: 1,
          H1: 1, H2: 1, H3: 1, H4: 1, H5: 1, H6: 1, SUMMARY: 1, SVG: 1, TABLE: 1,
          INPUT: 1, OL: 1, DETAILS: 1
        };

        function collectTextNodes(node, out) {
          if (node.nodeType === 3) {
            if (node.nodeValue && node.nodeValue.trim() !== '') out.push(node);
            return;
          }
          if (node.nodeType !== 1) return;
          if (BLOCKED[node.tagName]) return;
          if (node.classList && (node.classList.contains('kicker') || node.classList.contains('horizon-wrap') || node.classList.contains('note-controls') || node.classList.contains('notes-dock') || node.classList.contains('outcome-head') || node.classList.contains('twiddler-bar'))) {
            return;
          }
          var ch = node.childNodes;
          for (var i = 0; i < ch.length; i += 1) collectTextNodes(ch[i], out);
        }

        for (var ci = 0; ci < candidates.length; ci += 1) {
          var cand = candidates[ci];
          var textNodes = [];
          collectTextNodes(root, textNodes);
          for (var ti = 0; ti < textNodes.length; ti += 1) {
            var tn = textNodes[ti];
            var txt = tn.nodeValue;
            var m = cand.pattern.exec(txt);
            if (!m) continue;
            var lead = m[1] || '';
            var word = m[2] + (m[3] || '');
            var startIdx = m.index + lead.length;
            var before = txt.slice(0, startIdx);
            var after = txt.slice(startIdx + word.length);
            var frag = document.createDocumentFragment();
            if (before) frag.appendChild(document.createTextNode(before));
            var a = document.createElement('a');
            a.className = 'wiki-term';
            a.href = wikiUrlFor(cand.term.slug);
            if (!onLiveSite) {
              a.target = '_blank';
              a.rel = 'noopener noreferrer';
            }
            a.setAttribute('data-wiki', cand.term.slug);
            a.setAttribute('title', cand.term.summary);
            a.textContent = word;
            frag.appendChild(a);
            if (after) frag.appendChild(document.createTextNode(after));
            tn.parentNode.replaceChild(frag, tn);
            break;
          }
        }
      }

      bindWikiTermsInArticle();

      var wikiBySlug = {};
      for (var wi = 0; wi < WIKI_TERMS.length; wi += 1) {
        wikiBySlug[WIKI_TERMS[wi].slug] = WIKI_TERMS[wi];
      }

      var wikiGrid = document.getElementById('wiki-grid');
      var wikiFilter = document.getElementById('wiki-filter');
      var wikiTotalEl = document.getElementById('wiki-total-count');
      var wikiShownEl = document.getElementById('wiki-shown-count');
      if (wikiTotalEl) wikiTotalEl.textContent = String(WIKI_TERMS.length);

      function renderWikiLedger(q) {
        if (!wikiGrid) return;
        var needle = (q || '').trim().toLowerCase();
        var sorted = WIKI_TERMS.slice().sort(function (a, b) {
          if (a.kind !== b.kind) return a.kind === 'original' ? -1 : 1;
          return a.title.localeCompare(b.title);
        });
        wikiGrid.innerHTML = '';
        var shown = 0;
        for (var i = 0; i < sorted.length; i += 1) {
          var t = sorted[i];
          var hay = (t.title + ' ' + t.summary + ' ' + (t.body || '') + ' ' + (t.aliases || []).join(' ')).toLowerCase();
          if (needle && hay.indexOf(needle) === -1) continue;
          shown += 1;
          var cell = document.createElement('div');
          var btn = document.createElement('button');
          btn.type = 'button';
          btn.className = 'wiki-cell-btn';
          btn.setAttribute('data-wiki-open', t.slug);
          btn.textContent = t.title;
          var kindSpan = document.createElement('span');
          kindSpan.className = 'wiki-cell-kind mono';
          kindSpan.textContent = t.kind === 'original' ? 'my term' : 'standard';
          var p = document.createElement('p');
          p.className = 'wiki-cell-sum';
          p.textContent = t.summary;
          cell.appendChild(btn);
          cell.appendChild(kindSpan);
          cell.appendChild(p);
          wikiGrid.appendChild(cell);
        }
        if (wikiShownEl) wikiShownEl.textContent = shown + ' of ' + WIKI_TERMS.length;
      }
      renderWikiLedger('');
      if (wikiFilter) {
        wikiFilter.addEventListener('input', function () {
          renderWikiLedger(wikiFilter.value);
        });
      }

      var wikiPop = document.getElementById('wiki-popover');
      var openWikiAnchor = null;

      function closeWikiPopover() {
        if (wikiPop) wikiPop.classList.add('is-hidden');
        if (openWikiAnchor && openWikiAnchor.classList) openWikiAnchor.classList.remove('is-open');
        openWikiAnchor = null;
      }

      function showWikiPopover(slug, anchorEl) {
        var entry = wikiBySlug[slug];
        if (!entry || !wikiPop) return;
        if (openWikiAnchor && openWikiAnchor.classList) openWikiAnchor.classList.remove('is-open');
        openWikiAnchor = anchorEl;
        if (anchorEl && anchorEl.classList) anchorEl.classList.add('is-open');

        document.getElementById('wp-kind').textContent = entry.kind === 'original' ? 'my term · gas-lighting wiki' : 'standard term · gas-lighting wiki';
        document.getElementById('wp-title').textContent = entry.title;
        document.getElementById('wp-summary').textContent = entry.summary;
        document.getElementById('wp-body').textContent = entry.body || '';

        var linksBox = document.getElementById('wp-links');
        var linkTarget = onLiveSite ? (isEmbed ? ' target="_top"' : '') : ' target="_blank" rel="noopener noreferrer"';
        var htmlLinks = '<a href="' + escapeAttr(wikiUrlFor(entry.slug)) + '"' + linkTarget + '>/wiki/' + escapeAttr(entry.slug) + ' &#8599;</a>';
        if (entry.wikipedia) {
          htmlLinks += '<a href="' + escapeAttr(wikipediaHref(entry.wikipedia)) + '" target="_blank" rel="noopener noreferrer">Wikipedia &#8599;</a>';
        }
        linksBox.innerHTML = htmlLinks;

        wikiPop.classList.remove('is-hidden');
        var rect = anchorEl.getBoundingClientRect();
        var pw = Math.min(352, window.innerWidth - 24);
        var left = Math.min(Math.max(12, rect.left + rect.width / 2 - pw / 2), window.innerWidth - pw - 12);
        var top = rect.bottom + 10;
        var popH = wikiPop.offsetHeight || 190;
        if (top + popH > window.innerHeight - 12) {
          top = Math.max(64, rect.top - popH - 10);
        }
        wikiPop.style.left = left + 'px';
        wikiPop.style.top = top + 'px';
      }

      document.addEventListener('click', function (ev) {
        var t = ev.target;
        if (!(t instanceof Element)) return;
        var wTerm = t.closest('[data-wiki]');
        if (wTerm) {
          ev.preventDefault();
          var slug = wTerm.getAttribute('data-wiki');
          if (openWikiAnchor === wTerm && !wikiPop.classList.contains('is-hidden')) {
            closeWikiPopover();
          } else {
            showWikiPopover(slug, wTerm);
          }
          return;
        }
        var wCell = t.closest('[data-wiki-open]');
        if (wCell) {
          ev.preventDefault();
          showWikiPopover(wCell.getAttribute('data-wiki-open'), wCell);
          return;
        }
        if (wikiPop && !wikiPop.classList.contains('is-hidden') && !wikiPop.contains(t)) {
          closeWikiPopover();
        }
      });

      document.getElementById('wp-close').addEventListener('click', closeWikiPopover);

      var citePop = document.getElementById('cite-popover');
      var refFilter = document.getElementById('ref-filter');
      var refList = document.getElementById('ref-list');
      var refCount = document.getElementById('ref-count');

      if (refFilter && refList) {
        refFilter.addEventListener('input', function () {
          var q = refFilter.value.trim().toLowerCase();
          var items = refList.children;
          var count = 0;
          for (var i = 0; i < items.length; i += 1) {
            var li = items[i];
            var match = !q || li.getAttribute('value') === q || (li.textContent || '').toLowerCase().indexOf(q) !== -1;
            li.hidden = !match;
            if (match) count += 1;
          }
          if (refCount) refCount.textContent = count + ' of ' + items.length;
        });
      }

      var articleEl = document.getElementById('essay-prose');
      function findCiteAnchor(target) {
        return (target instanceof Element) ? target.closest('sup.cite a') : null;
      }
      function showCitePreview(ev) {
        var link = findCiteAnchor(ev.target);
        if (!link || !citePop) return;
        var href = link.getAttribute('href') || '';
        if (href.charAt(0) !== '#') return;
        var entry = document.getElementById(href.slice(1));
        if (!entry) return;
        document.getElementById('cp-num').textContent = '[' + href.replace('#ref-', '') + ']';
        document.getElementById('cp-html').innerHTML = entry.innerHTML;
        citePop.classList.remove('is-hidden');
        var rect = link.getBoundingClientRect();
        var pw = Math.min(352, window.innerWidth - 24);
        var left = Math.min(Math.max(12, rect.left + rect.width / 2 - pw / 2), window.innerWidth - pw - 12);
        var top = rect.bottom + 8;
        var ch = citePop.offsetHeight || 110;
        if (top + ch > window.innerHeight - 12) top = Math.max(64, rect.top - ch - 8);
        citePop.style.left = left + 'px';
        citePop.style.top = top + 'px';
      }
      function hideCitePreview(ev) {
        if (!ev || findCiteAnchor(ev.target)) {
          if (citePop) citePop.classList.add('is-hidden');
        }
      }
      if (articleEl) {
        articleEl.addEventListener('mouseover', showCitePreview);
        articleEl.addEventListener('mouseout', hideCitePreview);
        articleEl.addEventListener('focusin', showCitePreview);
        articleEl.addEventListener('focusout', hideCitePreview);
      }
      window.addEventListener('scroll', function () {
        if (citePop) citePop.classList.add('is-hidden');
      }, { passive: true });
      window.addEventListener('keydown', function (ev) {
        if (ev.key === 'Escape') {
          closeWikiPopover();
          if (citePop) citePop.classList.add('is-hidden');
        }
      });

      var YEARS = [];
      for (var y = 2019; y <= 2045; y += 1) YEARS.push(y);

      var HIST_R = [2.8974, 2.9083, 2.8520, 2.8299, 2.7885, 2.7215, 2.5613];
      var HIST_COST = [1.0593, 1.1072, 1.1446, 1.2439, 1.3921, 1.4848, 1.6095];
      var HIST_OMEGA = [0, 0, 56.3, 22.1, 41.4, 67.0, 160.2];

      var T_PROJ = [
        1322.6, 1364.6, 1409.0, 1493.2, 1565.7, 1641.0, 1719.3, 1798.4, 1881.7, 1960.8, 2041.9,
        2129.7, 2221.3, 2316.8, 2416.4, 2520.3, 2628.7, 2741.7, 2859.6, 2982.6, 3110.8
      ];
      var BEN_PROJ = [
        57.8, 61.6, 70.8, 76.4, 85.6, 92.2, 98.4, 105.4, 113.6, 120.5, 128.4,
        135.5, 143.0, 150.9, 159.2, 168.0, 177.2, 186.9, 197.2, 208.0, 219.4
      ];
      var B_PROJ = [
        1609.5, 1696.8, 1798.7, 1894.4, 1990.0, 2086.5, 2183.8, 2285.6, 2388.7, 2493.4, 2600.1,
        2735.3, 2876.2, 3022.9, 3175.6, 3334.4, 3499.5, 3671.0, 3849.0, 4033.8, 4225.4
      ];
      var I_OFF = [68.9, 67.0, 63.4, 57.9, 51.8, 45.1, 37.9, 29.1, 16.9];
      var CYC = [
        1.0, 1.02, 1.05, 0.72, 0.84, 1.04, 1.08, 1.03, 0.71, 0.86, 1.04,
        1.06, 1.02, 0.74, 0.89, 1.05, 1.06, 1.01, 0.75, 0.93, 1.03
      ];

      var PATH_DEFS = {
        reagan83: {
          label: '1983 scope restored',
          tau: 1.75, cap: 90.0, cola: 0.28, surtax: 0.0, scorp: false,
          wealth: 0, moore: false, haircut: false,
          defense: 0, gf: false,
          blockers: true, fatca: true, source: true,
          cycle: true, delay: false,
          note: 'Restoring the 1983 90% taxable wage share alongside a phased +1.75% payroll rate move and Chained CPI indexing keeps annual revenue above scheduled payouts, holds reserves above one full year of cost, and drops Treasury bond redemptions to zero.'
        },
        bargain: {
          label: 'bipartisan surtax + cap',
          tau: 1.05, cap: 88.0, cola: 0.24, surtax: 6.2, scorp: true,
          wealth: 0, moore: false, haircut: false,
          defense: 0, gf: false,
          blockers: true, fatca: true, source: true,
          cycle: true, delay: false,
          note: 'Splits the adjustment across a +1.05% payroll rate move (+0.525% each on workers and employers), an 88% wage base, Chained CPI, S-corp SECA parity, and a 6.2% realized capital surtax above $400,000 enforced by 30% FATCA withholding.'
        },
        panic2032: {
          label: '2032 cliff patch',
          tau: 2.50, cap: 88.5, cola: 0.30, surtax: 3.8, scorp: true,
          wealth: 0, moore: false, haircut: false,
          defense: 0, gf: false,
          blockers: true, fatca: true, source: true,
          cycle: true, delay: true,
          note: 'Models congressional inaction until OASI hits its Q4 2032 cliff: reserves drain to $0.56T before an emergency OASI and DI merger and an abrupt +2.50% payroll hike claw back a thin buffer at much steeper worker cost.'
        },
        surtax: {
          label: '12.4% capital + s-corp',
          tau: 0.0, cap: 82.5, cola: 0.0, surtax: 12.4, scorp: true,
          wealth: 0, moore: false, haircut: false,
          defense: 0, gf: false,
          blockers: true, fatca: true, source: true,
          cycle: true, delay: false,
          note: 'A standalone 12.4% surtax on realized Net Investment Income plus closing the S-corp pass-through exemption above $400,000 closes ~38% to 44% of the 75-year gap and extends solvency to 2043, showing why high-earner capital taxes still need a wage-base partner.'
        },
        wealth: {
          label: '$1.5T wealth levy',
          tau: 0.0, cap: 82.5, cola: 0.0, surtax: 0.0, scorp: false,
          wealth: 1500, moore: false, haircut: false,
          defense: 0, gf: false,
          blockers: true, fatca: true, source: true,
          cycle: true, delay: false,
          note: 'A one-time $1.5T wealth or unrealized-gains levy jumps reserves in 2027, then slides straight back into depletion by 2038 because annual benefit outflows still exceed recurring payroll receipts. Toggle the 16th Amendment strike-down below to test judicial clawback.'
        },
        defense: {
          label: '15% defense redirect',
          tau: 0.0, cap: 82.5, cola: 0.0, surtax: 0.0, scorp: false,
          wealth: 0, moore: false, haircut: false,
          defense: 15, gf: false,
          blockers: true, fatca: true, source: true,
          cycle: true, delay: false,
          note: 'Redirecting 15% of the $838.5B base defense budget (~$126B/yr indexed) breaks the 1983 contributory ring-fence and still exhausts reserves in 2038 because annual OASDI shortfalls climb past $400B/yr.'
        },
        baseline: {
          label: 'current law',
          tau: 0.0, cap: 82.5, cola: 0.0, surtax: 0.0, scorp: false,
          wealth: 0, moore: false, haircut: false,
          defense: 0, gf: false,
          blockers: true, fatca: true, source: true,
          cycle: true, delay: false,
          note: 'Without legislation, OASI depletes in Q4 2032 (automatic 22% retirement cut) and combined OASDI reserves deplete in Q3 2034 (automatic 17% cut, leaving 83% of scheduled benefits payable).'
        }
      };

      var PATH_ORDER = ['reagan83', 'bargain', 'panic2032', 'surtax', 'wealth', 'defense', 'baseline'];

      function computeKeep(cfg) {
        if (!cfg.blockers) return 0.96;
        var k = 0.72;
        if (cfg.fatca) k += 0.14;
        if (cfg.source) k += 0.08;
        return Number(k.toFixed(2));
      }

      function runModel(cfg) {
        var res = HIST_R.slice();
        var cost = HIST_COST.slice();
        var omg = HIST_OMEGA.slice();
        var depYr = null;
        var dTau = cfg.tau / 100;
        var capGain = (cfg.cap - 82.5) / 82.5;
        var keep = computeKeep(cfg);
        var unguardedKeep = 0.72;

        var cumCapYieldB = 0;
        var cumDefTransferB = 0;
        var cumGfBackstopB = 0;
        var cumRecoveredB = 0;
        var levy2027NetB = 0;
        var refund2029B = 0;
        var minCycDeltaB = 0;

        for (var i = 1; i < T_PROJ.length; i += 1) {
          var yr = 2025 + i;
          var prevB = res[res.length - 1] * 1000;
          var on = (!cfg.delay) || (yr >= 2033);
          var ramp = cfg.delay ? Math.max(0, yr - 2032) : i;
          var pCap = on ? Math.min(1, ramp / 3) : 0;
          var pTau = on ? Math.min(1, ramp / 4) : 0;

          var baseRateScaled = T_PROJ[i] * ((0.124 + dTau * pTau) / 0.124);
          var tPay = baseRateScaled * (1 + capGain * pCap * keep);
          var tPayUnguarded = baseRateScaled * (1 + capGain * pCap * unguardedKeep);

          var payrollB = T_PROJ[i] / 0.124;
          var niitRateShare = (cfg.surtax / 12.4) * 0.0123;
          var scorpRateShare = cfg.scorp ? 0.0052 : 0;
          var rawCapB = (on && yr >= 2027) ? (payrollB * (niitRateShare + scorpRateShare)) : 0;
          var cycMult = cfg.cycle ? CYC[i] : 1;
          var surB = rawCapB * keep * cycMult;
          var surUnguarded = rawCapB * unguardedKeep * cycMult;
          cumCapYieldB += surB;
          if (cfg.cycle && rawCapB > 0) {
            var troughLoss = rawCapB * keep * (cycMult - 1);
            if (troughLoss < minCycDeltaB) minCycDeltaB = troughLoss;
          }

          var defB = (on && cfg.defense > 0) ? (838.5 * (cfg.defense / 100) * Math.pow(1.032, i - 1)) : 0;
          cumDefTransferB += defB;

          var liqMult = cfg.haircut ? 0.78 : 1.0;
          var lumpB = 0;
          if (yr === 2027 && cfg.wealth > 0) {
            lumpB = cfg.wealth * liqMult * keep;
            levy2027NetB = lumpB;
            cumRecoveredB += Math.max(0, cfg.wealth * liqMult * (keep - unguardedKeep));
          }
          if (yr === 2029 && cfg.wealth > 0 && cfg.moore) {
            refund2029B = levy2027NetB * 0.70;
            lumpB -= refund2029B;
          }

          cumRecoveredB += Math.max(0, (tPay - tPayUnguarded) + (surB - surUnguarded));

          var bOut = B_PROJ[i] * Math.pow(1 - (cfg.cola / 100), on ? ramp : 0);
          cost.push(Number((bOut / 1000).toFixed(3)));

          var pureBase = (cfg.tau === 0 && cfg.cap === 82.5 && cfg.cola === 0 && cfg.surtax === 0 && !cfg.scorp && cfg.wealth === 0 && cfg.defense === 0 && !cfg.gf);
          var intr = 0;
          if (prevB > 0) {
            intr = (pureBase && i <= 8) ? I_OFF[i] : (prevB * 0.0285);
          }

          var net = (tPay + BEN_PROJ[i] + surB + defB + intr) - bOut;
          var rawNext = prevB + net + lumpB;
          if (rawNext <= 0) {
            if (depYr === null) depYr = yr;
            if (cfg.gf) {
              cumGfBackstopB += Math.abs(rawNext);
            }
          }
          var stepOmg = prevB > 0 ? Math.min(prevB, Math.max(0, -net)) : (cfg.gf ? Math.max(0, -net) : 0);
          omg.push(Math.round(stepOmg));
          var nxt = Math.max(0, rawNext);
          res.push(Number((nxt / 1000).toFixed(3)));
        }
        var endR = res[res.length - 1];
        var endRatio = Math.round((res[res.length - 2] / cost[cost.length - 1]) * 100);
        var gapPctClosed = Math.min(100, Math.round((((cfg.surtax / 12.4) * 1.23 + (cfg.scorp ? 0.52 : 0)) * (keep / 0.92) / 4.42) * 100));

        return {
          res: res,
          cost: cost,
          omg: omg,
          depYr: depYr,
          endR: endR,
          endRatio: endRatio,
          keep: keep,
          cumCapYieldT: cumCapYieldB / 1000,
          cumDefTransferT: cumDefTransferB / 1000,
          cumGfBackstopT: cumGfBackstopB / 1000,
          cumRecoveredT: cumRecoveredB / 1000,
          levy2027NetB: levy2027NetB,
          refund2029B: refund2029B,
          minCycDeltaB: minCycDeltaB,
          gapPctClosed: gapPctClosed
        };
      }

      function cloneCfg(d) {
        return {
          tau: d.tau, cap: d.cap, cola: d.cola,
          surtax: d.surtax, scorp: !!d.scorp,
          wealth: d.wealth, moore: !!d.moore, haircut: !!d.haircut,
          defense: d.defense, gf: !!d.gf,
          blockers: d.blockers !== false, fatca: d.fatca !== false, source: d.source !== false,
          cycle: d.cycle !== false, delay: !!d.delay
        };
      }

      var state = {
        theme: 'dark',
        activeKey: 'reagan83',
        isCustom: false,
        hoverIdx: 15,
        customCfg: cloneCfg(PATH_DEFS.reagan83),
        hitCurves: []
      };

      try {
        var st = localStorage.getItem('gl_solvency_theme');
        if (st === 'light' || st === 'dark') state.theme = st;
      } catch (e) {}

      var canvas = document.getElementById('horizon-canvas');
      var rTau = document.getElementById('r-tau');
      var rCap = document.getElementById('r-cap');
      var rCola = document.getElementById('r-cola');
      var rSurtax = document.getElementById('r-surtax');
      var rWealth = document.getElementById('r-wealth');
      var rDefense = document.getElementById('r-defense');

      var swDelay = document.getElementById('sw-delay');
      var swMoore = document.getElementById('sw-moore');
      var swHaircut = document.getElementById('sw-haircut');
      var swGf = document.getElementById('sw-gf');
      var swScorp = document.getElementById('sw-scorp');
      var swCycle = document.getElementById('sw-cycle');
      var swBlockers = document.getElementById('sw-blockers');
      var swFatca = document.getElementById('sw-fatca');
      var swSource = document.getElementById('sw-source');

      function allSeries() {
        var map = {};
        for (var i = 0; i < PATH_ORDER.length; i += 1) {
          var k = PATH_ORDER[i];
          map[k] = runModel(PATH_DEFS[k]);
        }
        if (state.isCustom) {
          map.custom = runModel(state.customCfg);
        }
        return map;
      }

      function drawHorizon(seriesMap) {
        if (!canvas) return;
        var box = canvas.parentElement.getBoundingClientRect();
        var w = Math.max(300, Math.floor(box.width));
        var h = Math.max(260, Math.floor(box.height));
        var dpr = window.devicePixelRatio || 1;
        canvas.width = Math.floor(w * dpr);
        canvas.height = Math.floor(h * dpr);
        var ctx = canvas.getContext('2d');
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
        ctx.clearRect(0, 0, w, h);

        var light = state.theme === 'light';
        var fg = light ? '#111111' : '#ededed';
        var hair = light ? 'rgba(0,0,0,0.07)' : 'rgba(255,255,255,0.07)';
        var ghost = light ? 'rgba(0,0,0,0.16)' : 'rgba(255,255,255,0.17)';
        var mutedTxt = light ? 'rgba(17,17,17,0.46)' : 'rgba(237,237,237,0.44)';
        var emerald = light ? '#059669' : '#10b981';
        var redZero = '#ef4444';

        var compact = w < 580;
        var padL = 44;
        var padR = compact ? 16 : 238;
        var padT = 18;
        var padB = 30;
        var pw = w - padL - padR;
        var ph = h - padT - padB;

        var activeId = state.isCustom ? 'custom' : state.activeKey;
        var activeSim = seriesMap[activeId];

        var maxY = 6.2;
        var checkKeys = PATH_ORDER.concat(state.isCustom ? ['custom'] : []);
        for (var ck = 0; ck < checkKeys.length; ck += 1) {
          var arr = seriesMap[checkKeys[ck]].res;
          for (var m = 0; m < arr.length; m += 1) {
            if (arr[m] > maxY) maxY = arr[m];
          }
        }
        maxY = Math.ceil((maxY + 0.3) * 2) / 2;

        function xOf(idx) { return padL + (idx / (YEARS.length - 1)) * pw; }
        function yOf(val) { return padT + ph - (Math.max(0, val) / maxY) * ph; }

        ctx.font = '11px "JetBrains Mono", ui-monospace, SFMono-Regular, Menlo, Consolas, monospace';
        ctx.textAlign = 'right';
        ctx.textBaseline = 'middle';
        for (var g = 0; g <= 4; g += 1) {
          var gv = (maxY / 4) * g;
          var gy = yOf(gv);
          ctx.strokeStyle = g === 0 ? (light ? 'rgba(0,0,0,0.24)' : 'rgba(255,255,255,0.22)') : hair;
          ctx.lineWidth = 1;
          ctx.beginPath();
          ctx.moveTo(padL, gy);
          ctx.lineTo(padL + pw, gy);
          ctx.stroke();
          ctx.fillStyle = g === 0 ? redZero : mutedTxt;
          ctx.fillText(g === 0 ? '$0' : '$' + gv.toFixed(1) + 'T', padL - 8, gy);
        }

        var idx2025 = 6;
        var x25 = xOf(idx2025);
        ctx.save();
        ctx.strokeStyle = light ? 'rgba(0,0,0,0.16)' : 'rgba(255,255,255,0.15)';
        ctx.setLineDash([2, 4]);
        ctx.beginPath();
        ctx.moveTo(x25, padT);
        ctx.lineTo(x25, padT + ph);
        ctx.stroke();
        ctx.restore();
        ctx.textAlign = 'left';
        ctx.fillStyle = mutedTxt;
        ctx.fillText('2025 actual ($2.56T)', x25 + 6, padT + 6);

        ctx.textAlign = 'center';
        ctx.textBaseline = 'top';
        var stepYr = compact ? 5 : 3;
        for (var yi = 0; yi < YEARS.length; yi += stepYr) {
          ctx.fillStyle = mutedTxt;
          ctx.fillText(String(YEARS[yi]), xOf(yi), padT + ph + 9);
        }
        if ((YEARS.length - 1) % stepYr !== 0) {
          ctx.fillText('2045', xOf(YEARS.length - 1), padT + ph + 9);
        }

        ctx.save();
        ctx.strokeStyle = light ? 'rgba(5,150,105,0.38)' : 'rgba(16,185,129,0.35)';
        ctx.lineWidth = 1.1;
        ctx.setLineDash([2, 4]);
        ctx.beginPath();
        for (var bi = idx2025; bi < YEARS.length; bi += 1) {
          var bx = xOf(bi);
          var by = yOf(activeSim.cost[bi]);
          if (bi === idx2025) ctx.moveTo(bx, by); else ctx.lineTo(bx, by);
        }
        ctx.stroke();
        ctx.restore();

        state.hitCurves = [];

        for (var pi = PATH_ORDER.length - 1; pi >= 0; pi -= 1) {
          var key = PATH_ORDER[pi];
          var sim = seriesMap[key];
          var pts = [];
          for (var ti = 0; ti < YEARS.length; ti += 1) {
            pts.push([xOf(ti), yOf(sim.res[ti])]);
          }
          state.hitCurves.push({ key: key, pts: pts });

          if (key === activeId) continue;
          ctx.save();
          ctx.strokeStyle = ghost;
          ctx.lineWidth = 1.25;
          ctx.beginPath();
          for (var q = idx2025; q < YEARS.length; q += 1) {
            if (q === idx2025) ctx.moveTo(pts[q][0], pts[q][1]);
            else ctx.lineTo(pts[q][0], pts[q][1]);
            if (sim.res[q] <= 0.0001) break;
          }
          ctx.stroke();
          ctx.restore();
        }

        ctx.save();
        ctx.strokeStyle = fg;
        ctx.lineWidth = 2;
        ctx.beginPath();
        for (var hIdx = 0; hIdx <= idx2025; hIdx += 1) {
          var hx0 = xOf(hIdx);
          var hy0 = yOf(HIST_R[hIdx]);
          if (hIdx === 0) ctx.moveTo(hx0, hy0); else ctx.lineTo(hx0, hy0);
        }
        ctx.stroke();
        ctx.restore();

        ctx.save();
        ctx.beginPath();
        for (var f = idx2025; f < YEARS.length; f += 1) {
          var fx = xOf(f);
          var fy = yOf(activeSim.res[f]);
          if (f === idx2025) ctx.moveTo(fx, fy); else ctx.lineTo(fx, fy);
        }
        ctx.lineTo(xOf(YEARS.length - 1), yOf(0));
        ctx.lineTo(xOf(idx2025), yOf(0));
        ctx.closePath();
        ctx.fillStyle = activeSim.depYr ? 'rgba(239, 68, 68, 0.07)' : 'rgba(16, 185, 129, 0.09)';
        ctx.fill();
        ctx.restore();

        for (var s = idx2025; s < YEARS.length - 1; s += 1) {
          var r0 = activeSim.res[s];
          var r1 = activeSim.res[s + 1];
          var zeroSeg = r1 <= 0.0001;
          ctx.strokeStyle = zeroSeg ? redZero : emerald;
          ctx.lineWidth = 2.4;
          ctx.beginPath();
          ctx.moveTo(xOf(s), yOf(r0));
          ctx.lineTo(xOf(s + 1), yOf(r1));
          ctx.stroke();
        }

        if (activeSim.depYr) {
          var dIdx = activeSim.depYr - 2019;
          ctx.fillStyle = redZero;
          ctx.beginPath();
          ctx.arc(xOf(dIdx), yOf(0), 4, 0, Math.PI * 2);
          ctx.fill();
        }

        var curIdx = Math.max(0, Math.min(YEARS.length - 1, state.hoverIdx));
        var cxLine = xOf(curIdx);
        var cyDot = yOf(activeSim.res[curIdx]);
        ctx.save();
        ctx.strokeStyle = light ? 'rgba(0,0,0,0.22)' : 'rgba(255,255,255,0.22)';
        ctx.lineWidth = 1;
        ctx.beginPath();
        ctx.moveTo(cxLine, padT);
        ctx.lineTo(cxLine, padT + ph);
        ctx.stroke();
        ctx.restore();

        ctx.fillStyle = activeSim.res[curIdx] <= 0.0001 ? redZero : emerald;
        ctx.beginPath();
        ctx.arc(cxLine, cyDot, 4.5, 0, Math.PI * 2);
        ctx.fill();

        if (!compact) {
          var rightLabels = [];
          var labelKeys = ['reagan83', 'bargain', 'panic2032'];
          if (state.isCustom) labelKeys.push('custom');
          for (var lk = 0; lk < labelKeys.length; lk += 1) {
            var idK = labelKeys[lk];
            var sm = seriesMap[idK];
            var txt = idK === 'custom'
              ? ('active mix · ' + (sm.depYr ? ('0 in ' + sm.depYr) : ('$' + sm.endR.toFixed(2) + 'T')))
              : (PATH_DEFS[idK].label + ' · $' + sm.endR.toFixed(2) + 'T');
            rightLabels.push({
              key: idK,
              y: yOf(sm.endR),
              text: txt,
              active: idK === activeId,
              zero: sm.endR <= 0.0001
            });
          }
          rightLabels.push({
            key: 'buffer',
            y: yOf(activeSim.cost[YEARS.length - 1]),
            text: '1-yr cost buffer',
            active: false,
            buffer: true
          });

          rightLabels.sort(function (a, b) { return a.y - b.y; });
          for (var pass = 1; pass < rightLabels.length; pass += 1) {
            if (rightLabels[pass].y - rightLabels[pass - 1].y < 16) {
              rightLabels[pass].y = rightLabels[pass - 1].y + 16;
            }
          }

          ctx.textAlign = 'left';
          ctx.textBaseline = 'middle';
          for (var rl = 0; rl < rightLabels.length; rl += 1) {
            var item = rightLabels[rl];
            if (item.active) {
              ctx.fillStyle = item.zero ? redZero : emerald;
            } else if (item.buffer) {
              ctx.fillStyle = light ? 'rgba(5,150,105,0.65)' : 'rgba(16,185,129,0.55)';
            } else {
              ctx.fillStyle = mutedTxt;
            }
            ctx.fillText(item.text, padL + pw + 10, item.y);
          }

          var cliffMarks = [
            { key: 'baseline', yr: 2034, lbl: 'current law · 2034' },
            { key: 'wealth', yr: 2038, lbl: 'wealth / defense · 2038' },
            { key: 'surtax', yr: 2043, lbl: 'capital + s-corp · 2043' }
          ];
          ctx.textAlign = 'center';
          ctx.textBaseline = 'bottom';
          for (var cm = 0; cm < cliffMarks.length; cm += 1) {
            var mk = cliffMarks[cm];
            var isActCliff = (activeId === mk.key) || (mk.key === 'wealth' && activeId === 'defense');
            ctx.fillStyle = isActCliff ? redZero : mutedTxt;
            var my = yOf(0) - (cm === 1 ? 18 : 5);
            ctx.fillText(mk.lbl, xOf(mk.yr - 2019), my);
          }
        }
      }

      function syncUI() {
        document.body.setAttribute('data-theme', state.theme);
        var seriesMap = allSeries();
        var activeId = state.isCustom ? 'custom' : state.activeKey;
        var sim = seriesMap[activeId];
        var cfg = state.isCustom ? state.customCfg : PATH_DEFS[state.activeKey];

        var picks = document.querySelectorAll('[data-path]');
        for (var i = 0; i < picks.length; i += 1) {
          var pk = picks[i].getAttribute('data-path');
          var on = (!state.isCustom) && (pk === state.activeKey);
          picks[i].classList.toggle('is-traced', on);
          picks[i].classList.toggle('is-zero', on && seriesMap[pk].depYr !== null);
        }

        var entries = document.querySelectorAll('[data-entry]');
        for (var e = 0; e < entries.length; e += 1) {
          var ek = entries[e].getAttribute('data-entry');
          var activeNote = (!state.isCustom && ek === state.activeKey) ||
            (state.isCustom && (
              (ek === 'wealth' && cfg.wealth > 0) ||
              (ek === 'defense' && (cfg.defense > 0 || cfg.gf)) ||
              (ek === 'surtax' && (cfg.surtax > 0 || cfg.scorp)) ||
              (ek === 'bargain' && (!cfg.blockers || !cfg.fatca || !cfg.source))
            ));
          entries[e].classList.toggle('is-linked', activeNote);
        }

        var idx = Math.max(0, Math.min(YEARS.length - 1, state.hoverIdx));
        var yr = YEARS[idx];
        var rVal = sim.res[idx];
        var cVal = sim.cost[idx];
        var ratio = cVal > 0 ? Math.round((rVal / cVal) * 100) : 0;

        document.getElementById('year-cursor').textContent = yr + (yr <= 2025 ? ' · actual' : ' · projected');

        var roRes = document.getElementById('ro-reserves');
        if (rVal <= 0.0001) {
          roRes.textContent = cfg.gf ? '$0.00T (GF backstopped)' : '$0.00T (depleted)';
          roRes.classList.add('is-zero');
        } else {
          roRes.textContent = '$' + rVal.toFixed(2) + 'T (' + ratio + '% of cost)';
          roRes.classList.remove('is-zero');
        }

        document.getElementById('ro-omega').textContent = '$' + sim.omg[idx] + 'B';
        document.getElementById('ro-capture').textContent = Math.round(sim.keep * 100) + '%';

        var roEnd = document.getElementById('ro-end');
        if (sim.depYr) {
          roEnd.textContent = cfg.gf ? ('0 in ' + sim.depYr + ' ($' + sim.cumGfBackstopT.toFixed(2) + 'T GF debt)') : ('exhausted in ' + sim.depYr);
          roEnd.classList.add('is-zero');
        } else {
          roEnd.textContent = '$' + sim.endR.toFixed(2) + 'T (' + sim.endRatio + '% buffer)';
          roEnd.classList.remove('is-zero');
        }

        var dkLabel = document.getElementById('dk-label');
        dkLabel.textContent = state.isCustom ? 'custom note logic' : PATH_DEFS[state.activeKey].label;
        dkLabel.classList.toggle('is-zero', sim.depYr !== null);

        var dkEnd = document.getElementById('dk-end');
        dkEnd.textContent = sim.depYr ? ('0 in ' + sim.depYr) : ('$' + sim.endR.toFixed(2) + 'T');
        dkEnd.classList.toggle('is-zero', sim.depYr !== null);

        document.getElementById('dk-omg').textContent = '$' + sim.omg[15] + 'B';
        document.getElementById('dk-cap').textContent = Math.round(sim.keep * 100) + '%';

        var noteEl = document.getElementById('ro-note');
        if (state.isCustom) {
          if (sim.depYr) {
            noteEl.textContent = cfg.gf
              ? ('Active mix exhausts trust fund reserves in ' + sim.depYr + ' and waives the 1983 ring-fence, shifting $' + sim.cumGfBackstopT.toFixed(2) + 'T in shortfalls onto general taxes and public debt through 2045.')
              : ('Active mix exhausts combined OASDI reserves in ' + sim.depYr + '. Recurring dedicated inflows must match or exceed annual benefit growth to keep the Treasury redemption offset at zero.');
          } else {
            noteEl.textContent = 'Active mix sustains combined OASDI reserves at $' + sim.endR.toFixed(2) + 'T in 2045 (' + sim.endRatio + '% of annual cost) with ' + Math.round(sim.keep * 100) + '% high-earner base capture and a ' + yr + ' Treasury offset of $' + sim.omg[idx] + 'B.';
          }
        } else {
          noteEl.textContent = PATH_DEFS[state.activeKey].note;
        }

        document.getElementById('v-tau').textContent = '+' + cfg.tau.toFixed(2) + '%';
        document.getElementById('v-cap').textContent = cfg.cap.toFixed(1) + '%';
        document.getElementById('v-cola').textContent = cfg.cola === 0 ? '0.00%/yr' : '-' + cfg.cola.toFixed(2) + '%/yr';
        document.getElementById('v-surtax').textContent = cfg.surtax.toFixed(1) + '%';
        document.getElementById('v-wealth').textContent = '$' + Math.round(cfg.wealth) + 'B';
        var defInitB = Math.round(838.5 * (cfg.defense / 100));
        document.getElementById('v-defense').textContent = cfg.defense + '% ($' + defInitB + 'B/yr)';

        swDelay.classList.toggle('is-on', !!cfg.delay);
        swMoore.classList.toggle('is-on', !!cfg.moore);
        swHaircut.classList.toggle('is-on', !!cfg.haircut);
        swGf.classList.toggle('is-on', !!cfg.gf);
        swScorp.classList.toggle('is-on', !!cfg.scorp);
        swCycle.classList.toggle('is-on', !!cfg.cycle);
        swBlockers.classList.toggle('is-on', !!cfg.blockers);
        swFatca.classList.toggle('is-on', !!cfg.fatca);
        swSource.classList.toggle('is-on', !!cfg.source);

        var vdWealth = document.getElementById('vd-wealth');
        var stWealth = document.getElementById('st-wealth');
        if (cfg.wealth > 0) {
          var wTxt = '2027 net injection: +$' + Math.round(sim.levy2027NetB) + 'B';
          if (cfg.moore) wTxt += ' · 2029 16th Amendment refund: -$' + Math.round(sim.refund2029B) + 'B';
          wTxt += sim.depYr ? (' · still depletes in ' + sim.depYr + ' (flow deficit unresolved).') : (' · 2045 reserves: $' + sim.endR.toFixed(2) + 'T (carried by recurring levers).');
          vdWealth.textContent = wTxt;
          stWealth.textContent = sim.depYr ? ('+$' + Math.round(sim.levy2027NetB) + 'B in 2027 · depletes ' + sim.depYr) : ('+$' + Math.round(sim.levy2027NetB) + 'B in 2027 · solvent');
          stWealth.classList.toggle('zero-stat', !!sim.depYr);
        } else {
          vdWealth.textContent = 'levy inactive ($0B) · click heading or drag slider to test a one-time capital injection.';
          stWealth.textContent = 'preset: spikes 2027 · depletes 2038';
          stWealth.classList.add('zero-stat');
        }

        var vdDef = document.getElementById('vd-defense');
        var stDef = document.getElementById('st-defense');
        var ringBroken = (cfg.defense > 0 || cfg.gf);
        vdDef.textContent = (ringBroken ? '1983 ring-fence breached' : '1983 ring-fence intact') +
          ' · defense redirect: $' + sim.cumDefTransferT.toFixed(2) + 'T (2026 to 2045)' +
          (cfg.gf ? (' · general-fund debt backstop: $' + sim.cumGfBackstopT.toFixed(2) + 'T.') : '.');
        stDef.textContent = ringBroken
          ? (sim.depYr ? ('ring-fence breached · 0 in ' + sim.depYr) : 'ring-fence breached · solvent')
          : 'preset: breaks ring-fence · depletes 2038';
        stDef.classList.toggle('zero-stat', ringBroken || !!sim.depYr);

        var vdSur = document.getElementById('vd-surtax');
        var stSur = document.getElementById('st-surtax');
        if (cfg.surtax > 0 || cfg.scorp) {
          vdSur.textContent = '2027 to 2045 yield: $' + sim.cumCapYieldT.toFixed(2) + 'T · closes ~' + sim.gapPctClosed + '% of 75-yr deficit' +
            (cfg.cycle ? (' · deepest recession trough dip: ' + Math.round(sim.minCycDeltaB) + 'B/yr.') : ' · smooth cycle assumed.');
          stSur.textContent = 'closes ~' + sim.gapPctClosed + '% of 75-yr gap';
        } else {
          vdSur.textContent = '0.0% capital surtax · S-corp loophole open · $0.00T cumulative high-earner non-payroll yield.';
          stSur.textContent = 'closes ~32% to 48% of 75-yr gap';
        }

        var vdFatca = document.getElementById('vd-fatca');
        var stFatca = document.getElementById('st-fatca');
        var capPct = Math.round(sim.keep * 100);
        vdFatca.textContent = 'effective high-earner capture: ' + capPct + '% (' + (100 - capPct) + '% leakage) · enforcement recovers +$' + sim.cumRecoveredT.toFixed(2) + 'T vs. unguarded offshore blockers (2026 to 2045).';
        stFatca.textContent = capPct + '% active capture vs. 72% unguarded';
        stFatca.classList.toggle('zero-stat', capPct <= 75);

        drawHorizon(seriesMap);
      }

      function syncInputsFromCfg(c) {
        rTau.value = String(c.tau);
        rCap.value = String(c.cap);
        rCola.value = String(c.cola);
        rSurtax.value = String(c.surtax);
        rWealth.value = String(c.wealth);
        rDefense.value = String(c.defense);
      }

      function loadPathIntoControls(key) {
        var d = PATH_DEFS[key];
        if (!d) return;
        state.activeKey = key;
        state.isCustom = false;
        state.customCfg = cloneCfg(d);
        syncInputsFromCfg(state.customCfg);
        syncUI();
      }

      function ensureCustom() {
        if (!state.isCustom) {
          state.customCfg = cloneCfg(PATH_DEFS[state.activeKey]);
          state.isCustom = true;
        }
      }

      function onSliderInput() {
        ensureCustom();
        state.customCfg.tau = parseFloat(rTau.value);
        state.customCfg.cap = parseFloat(rCap.value);
        state.customCfg.cola = parseFloat(rCola.value);
        state.customCfg.surtax = parseFloat(rSurtax.value);
        state.customCfg.wealth = parseFloat(rWealth.value);
        state.customCfg.defense = parseFloat(rDefense.value);
        syncUI();
      }

      document.getElementById('theme-toggle').addEventListener('click', function () {
        state.theme = state.theme === 'dark' ? 'light' : 'dark';
        try { localStorage.setItem('gl_solvency_theme', state.theme); } catch (e) {}
        syncUI();
      });

      var pathBtns = document.querySelectorAll('[data-path]');
      for (var pb = 0; pb < pathBtns.length; pb += 1) {
        pathBtns[pb].addEventListener('click', function (ev) {
          loadPathIntoControls(ev.currentTarget.getAttribute('data-path'));
        });
      }

      var loadBtns = document.querySelectorAll('[data-load]');
      for (var lb = 0; lb < loadBtns.length; lb += 1) {
        loadBtns[lb].addEventListener('click', function (ev) {
          loadPathIntoControls(ev.currentTarget.getAttribute('data-load'));
        });
      }

      document.getElementById('btn-scroll-top').addEventListener('click', function () {
        var stg = document.getElementById('horizon-stage');
        if (stg && stg.scrollIntoView) stg.scrollIntoView({ behavior: 'smooth', block: 'start' });
      });

      document.getElementById('btn-reset-83').addEventListener('click', function () {
        loadPathIntoControls('reagan83');
      });

      [rTau, rCap, rCola, rSurtax, rWealth, rDefense].forEach(function (inp) {
        inp.addEventListener('input', onSliderInput);
      });

      function bindToggle(el, prop, autoActivateWealth) {
        el.addEventListener('click', function () {
          ensureCustom();
          state.customCfg[prop] = !state.customCfg[prop];
          if (autoActivateWealth && state.customCfg[prop] && state.customCfg.wealth === 0) {
            state.customCfg.wealth = 1500;
            rWealth.value = '1500';
          }
          syncUI();
        });
      }

      bindToggle(swDelay, 'delay', false);
      bindToggle(swMoore, 'moore', true);
      bindToggle(swHaircut, 'haircut', true);
      bindToggle(swGf, 'gf', false);
      bindToggle(swScorp, 'scorp', false);
      bindToggle(swCycle, 'cycle', false);
      bindToggle(swBlockers, 'blockers', false);
      bindToggle(swFatca, 'fatca', false);
      bindToggle(swSource, 'source', false);

      function moveCursor(clientX) {
        var r = canvas.getBoundingClientRect();
        var compact = r.width < 580;
        var padL = 44;
        var padR = compact ? 16 : 238;
        var pw = Math.max(1, r.width - padL - padR);
        var frac = (clientX - r.left - padL) / pw;
        state.hoverIdx = Math.max(0, Math.min(YEARS.length - 1, Math.round(frac * (YEARS.length - 1))));
        syncUI();
      }

      canvas.addEventListener('mousemove', function (ev) { moveCursor(ev.clientX); });
      canvas.addEventListener('click', function (ev) {
        var r = canvas.getBoundingClientRect();
        var mx = ev.clientX - r.left;
        var my = ev.clientY - r.top;
        var bestKey = null;
        var bestDist = 18;
        for (var c = 0; c < state.hitCurves.length; c += 1) {
          var hc = state.hitCurves[c];
          for (var p = 6; p < hc.pts.length; p += 1) {
            var dx = hc.pts[p][0] - mx;
            var dy = hc.pts[p][1] - my;
            var d = Math.sqrt(dx * dx + dy * dy);
            if (d < bestDist) {
              bestDist = d;
              bestKey = hc.key;
            }
          }
        }
        if (bestKey) loadPathIntoControls(bestKey);
        else moveCursor(ev.clientX);
      });

      canvas.addEventListener('touchstart', function (ev) {
        if (ev.touches && ev.touches[0]) moveCursor(ev.touches[0].clientX);
      }, { passive: true });
      canvas.addEventListener('touchmove', function (ev) {
        if (ev.touches && ev.touches[0]) moveCursor(ev.touches[0].clientX);
      }, { passive: true });

      function notifyParentHeight() {
        if (!isEmbed || !window.parent || window.parent === window) return;
        try {
          var h = Math.max(document.body.scrollHeight, document.documentElement.scrollHeight);
          window.parent.postMessage({ type: 'oasdi-solvency-height', height: h }, '*');
        } catch (e) {}
      }
      window.addEventListener('message', function (ev) {
        if (!ev || !ev.data || ev.data.type !== 'oasdi-solvency-theme') return;
        var nextTheme = ev.data.theme === 'light' ? 'light' : 'dark';
        if (state.theme !== nextTheme) {
          state.theme = nextTheme;
          syncUI();
        }
      });
      if (typeof ResizeObserver !== 'undefined') {
        var ro = new ResizeObserver(function () { notifyParentHeight(); });
        ro.observe(document.body);
      }
      window.addEventListener('resize', function () { syncUI(); notifyParentHeight(); });
      syncUI();
      notifyParentHeight();
    })();
  </script>
</body>
</html>