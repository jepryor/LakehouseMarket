---
layout: default
title: Around the Neighborhood
---

# Around the Neighborhood

A current snapshot of Lakehouse and nearby apartment communities.

## Current summary

| Property | Listed | Immediately available | 1 Bedroom rent / 30-day trend | 2 Bedroom rent / 30-day trend |
|:---------|-------:|----------------------:|-----------------------------:|-----------------------------:|
{% for property in site.data.neighborhoodCurrentSummary %}| {{ property.property }} | {{ property.TotalListings }} | {{ property.AvailableNow }} | ${{ property.AvgRent_1BR }} {% if property.Trend_1BR == "Up" %}🔼{% elsif property.Trend_1BR == "Down" %}🔽{% else %}➡️{% endif %} | ${{ property.AvgRent_2BR }} {% if property.Trend_2BR == "Up" %}🔼{% elsif property.Trend_2BR == "Down" %}🔽{% else %}➡️{% endif %} |
{% endfor %}

<script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>

## Monthly trends

*Monthly averages smooth the daily noise*

<div class="monthly-chart-grid">
  <section>
    <h3>Average rent</h3>
    <div class="monthly-trend-chart-container"><canvas id="neighborhoodRentChart" aria-label="Neighborhood monthly average rent by property"></canvas></div>
  </section>
  <section>
    <h3>Average inventory</h3>
    <div class="monthly-trend-chart-container"><canvas id="neighborhoodInventoryChart" aria-label="Neighborhood monthly average inventory by property"></canvas></div>
  </section>
  <section>
    <h3>Average immediate availability</h3>
    <div class="monthly-trend-chart-container"><canvas id="neighborhoodAvailableChart" aria-label="Neighborhood monthly average immediate availability by property"></canvas></div>
  </section>
</div>

## Daily listed and available units

<div class="monthly-chart-grid">
  <section>
    <h3>Daily inventory</h3>
    <div class="monthly-trend-chart-container"><canvas id="neighborhoodInventoryDailyChart" aria-label="Neighborhood daily inventory by property"></canvas></div>
  </section>
  <section>
    <h3>Daily immediate availability</h3>
    <div class="monthly-trend-chart-container"><canvas id="neighborhoodAvailableDailyChart" aria-label="Neighborhood daily immediate availability by property"></canvas></div>
  </section>
</div>

<script>
  const neighborhoodTrio = {{ site.data.neighborhoodMonthlyTrio | jsonify }};
  const neighborhoodDaily = {{ site.data.neighborhoodInventoryAndAvailability | jsonify }};

  const properties = Array.from(new Set([
    ...neighborhoodTrio.map(row => row.Property),
    ...neighborhoodDaily.map(row => row.Property)
  ])).filter(Boolean).sort();

  const propertyPalette = {
    'Lakehouse': '#f7d774',
    'Versa': '#2563eb',
    'The Westley': '#16a34a',
    'Juniper': '#dc2626',
    'Marlow': '#9467bd',
    '10x Living': '#ea580c'
  };

  const fallbackColors = ['#9fc4d2', '#d39a63', '#85ad91', '#b8a4ff', '#e6b47f', '#d9d1ff'];

  function monthLabels(data) {
    return Array.from(new Set(data.map(row => row.Month.slice(0, 7)))).sort();
  }

  function monthDisplay(month) {
    const [year, monthNumber] = month.split('-');
    return new Date(Number(year), Number(monthNumber) - 1, 1)
      .toLocaleDateString(undefined, { month: 'short', year: 'numeric' });
  }

  function makePropertyDatasets(data, labels, field, monthField) {
    return properties.map((property, index) => {
      const valuesByLabel = new Map(
        data
          .filter(row => row.Property === property && row.Series === 'Total')
          .map(row => [
            monthField === 'Month'
              ? row[monthField].slice(0, 7)
              : row[monthField].slice(0, 10),
            row[field]
          ])
      );

      return {
        label: property,
        data: labels.map(label => valuesByLabel.has(label) ? valuesByLabel.get(label) : null),
        borderColor: propertyPalette[property] || fallbackColors[index % fallbackColors.length],
        backgroundColor: propertyPalette[property] || fallbackColors[index % fallbackColors.length],
        borderWidth: 2,
        pointRadius: 2,
        pointHoverRadius: 5,
        tension: 0.2,
        cubicInterpolationMode: 'monotone',
        spanGaps: true
      };
    });
  }

  function makeNeighborhoodChart(canvasId, data, labels, field, monthField, axisTitle, currency, beginAtZero) {
    new Chart(document.getElementById(canvasId), {
      type: 'line',
      data: {
        labels,
        datasets: makePropertyDatasets(data, labels, field, monthField)
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        interaction: { mode: 'index', intersect: false },
        plugins: {
          legend: { display: true, position: 'top' },
          tooltip: {
            callbacks: {
              title(items) {
                return monthField === 'Month' ? monthDisplay(items[0].label) : new Date(`${items[0].label}T00:00:00`).toLocaleDateString();
              },
              label(context) {
                const value = context.parsed.y;
                return `${context.dataset.label}: ${currency ? '$' : ''}${value.toLocaleString()}`;
              }
            }
          }
        },
        scales: {
          x: {
            title: { display: true, text: monthField === 'Month' ? 'Month' : 'Snapshot date' },
            ticks: monthField === 'Month' ? {
              callback(value, index) { return monthDisplay(labels[index]); },
              maxTicksLimit: 12
            } : { maxTicksLimit: 12 }
          },
          y: {
            beginAtZero,
            title: { display: true, text: axisTitle },
            ticks: currency ? {
              callback(value) { return `$${value.toLocaleString()}`; }
            } : {}
          }
        }
      }
    });
  }

  const monthlyLabels = monthLabels(neighborhoodTrio);
  makeNeighborhoodChart('neighborhoodRentChart', neighborhoodTrio, monthlyLabels, 'AverageRent', 'Month', 'Average monthly rent', true, false);
  makeNeighborhoodChart('neighborhoodInventoryChart', neighborhoodTrio, monthlyLabels, 'AverageInventory', 'Month', 'Average monthly listed units', false, true);
  makeNeighborhoodChart('neighborhoodAvailableChart', neighborhoodTrio, monthlyLabels, 'AverageAvailable', 'Month', 'Average monthly immediate availability', false, true);

  const dailyLabels = Array.from(new Set(
    neighborhoodDaily.map(row => row.SnapshotDay.slice(0, 10))
  )).sort();

  makeNeighborhoodChart('neighborhoodInventoryDailyChart', neighborhoodDaily, dailyLabels, 'Inventory', 'SnapshotDay', 'Daily listed units', false, true);
  makeNeighborhoodChart('neighborhoodAvailableDailyChart', neighborhoodDaily, dailyLabels, 'Available', 'SnapshotDay', 'Daily immediate availability', false, true);
</script>

<style>
  .monthly-chart-grid { display: grid; gap: 24px; }
  .monthly-chart-grid section { min-width: 0; }
  .monthly-trend-chart-container { width: 100%; height: 440px; }
  .monthly-trend-chart-container canvas { width: 100% !important; height: 100% !important; }
  @media (min-width: 760px) {
    .monthly-chart-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
    .monthly-chart-grid section:last-child { grid-column: 1 / -1; }
  }
  @media (max-width: 700px) {
    .monthly-trend-chart-container { height: 380px; }
  }
</style>
