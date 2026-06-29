<style>
    * {
        box-sizing: border-box;
    }

    body {
        font-family: 'Arial', sans-serif;
        color: #2c3e50;
        line-height: 1.5;
        margin: 0;
        padding: 0;
        font-size: 10pt;
    }

    /* Header Section */
    .header-container {
        display: table;
        width: 100%;
        border-bottom: 2px solid #2c3e50;
        padding-bottom: 15px;
        margin-bottom: 18px;
    }

    .header-left {
        display: table-cell;
        width: 75%;
        vertical-align: middle;
    }

    .header-right {
        display: table-cell;
        width: 25%;
        vertical-align: middle;
        text-align: right;
    }

    .avatar {
        width: 110px;
        height: 150px;
        object-fit: cover;
        border-radius: 4px;
        border: 1px solid #cbd5e0;
    }

    .name {
        font-size: 22pt;
        font-weight: bold;
        color: #1a365d;
        text-transform: uppercase;
        letter-spacing: 0.5px;
        margin: 0 0 4px 0;
    }

    .title {
        font-size: 12pt;
        color: #4a5568;
        font-weight: bold;
        margin: 0 0 12px 0;
    }

    .contact-grid {
        display: table;
        width: 100%;
        margin-top: 8px;
    }

    .contact-row {
        display: table-row;
    }

    .contact-item {
        display: table-cell;
        width: 50%;
        font-size: 9.5pt;
        color: #4a5568;
        padding-bottom: 4px;
    }

    /* Section Styling */
    .section-title {
        font-size: 12pt;
        font-weight: bold;
        color: #1a365d;
        text-transform: uppercase;
        border-left: 4px solid #1a365d;
        padding-left: 8px;
        margin-top: 18px;
        margin-bottom: 10px;
    }

    p.objective {
        text-align: justify;
        margin: 0 0 12px 0;
    }

    /* Experience & Education Block */
    .block {
        margin-bottom: 12px;
    }

    .block-header {
        display: table;
        width: 100%;
        font-weight: bold;
        color: #2d3748;
        margin-bottom: 4px;
    }

    .block-title {
        display: table-cell;
        text-align: left;
    }

    .block-date {
        display: table-cell;
        text-align: right;
        font-weight: normal;
        color: #718096;
        font-size: 9pt;
    }

    .block-subtitle {
        font-style: italic;
        color: #4a5568;
        margin-bottom: 6px;
    }

    ul {
        margin: 0;
        padding-left: 18px;
    }

    li {
        margin-bottom: 4px;
        text-align: justify;
    }

    /* Skills Layout */
    .skills-table {
        display: table;
        width: 100%;
        margin-top: 4px;
    }

    .skills-row {
        display: table-row;
    }

    .skills-cell-title {
        display: table-cell;
        width: 30%;
        font-weight: bold;
        color: #2d3748;
        padding-bottom: 8px;
        vertical-align: top;
    }

    .skills-cell-desc {
        display: table-cell;
        width: 70%;
        padding-bottom: 8px;
        vertical-align: top;
        text-align: justify;
    }
