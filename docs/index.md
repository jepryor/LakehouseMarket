---
layout: default
title: Lakehouse Monthly Market Summary
---
{% assign rent = site.data.currentSummary.first %}

# Today's Summary

<p class="summary-neighborhood-link"><a href="{{ '/around-the-neighborhood.html' | relative_url }}">Check out rent trends at other properties in Downtown Columbia</a></p>

Lakehouse is currently advertising **{{ rent.TotalListings }}** apartments with **{{ rent.AvailableNow }}** available for immediate occupancy. The vacancy rate is {{ rent.pctVacant }}%.

| Bedrooms | Available | Average Rent / 30-Day Trend |
|:----------|---------:|---------------------:|
| [Studio <span aria-hidden="true">↗</span>](https://www.lakehouselps.com/floor-plans/apartments?studio=0){:target="_blank" rel="noopener noreferrer"} | {{ rent.StudioCount }} | ${{ rent.AvgRent_0BR }} {% if rent.Trend_0BR == "Up" %}🔼{% elsif rent.Trend_0BR == "Down" %}🔽{% else %}➡️{% endif %} |
| [One Bedroom <span aria-hidden="true">↗</span>](https://www.lakehouselps.com/floor-plans/apartments?one_bed=1){:target="_blank" rel="noopener noreferrer"} | {{ rent["1brCount"] }} | ${{ rent.AvgRent_1BR }} {% if rent.Trend_1BR == "Up" %}🔼{% elsif rent.Trend_1BR == "Down" %}🔽{% else %}➡️{% endif %} |
| [One Bedroom + Den <span aria-hidden="true">↗</span>](https://www.lakehouselps.com/floor-plans/apartments?one_bed_den=1){:target="_blank" rel="noopener noreferrer"} | {{ rent["1brDenCount"] }} | ${{ rent.AvgRent_1BRDen }} {% if rent.Trend_1BRDen == "Up" %}🔼{% elsif rent.Trend_1BRDen == "Down" %}🔽{% else %}➡️{% endif %} |
| [Two Bedroom <span aria-hidden="true">↗</span>](https://www.lakehouselps.com/floor-plans/apartments?two_bed=2){:target="_blank" rel="noopener noreferrer"} | {{ rent["2brCount"] }} | ${{ rent.AvgRent_2BR }} {% if rent.Trend_2BR == "Up" %}🔼{% elsif rent.Trend_2BR == "Down" %}🔽{% else %}➡️{% endif %} |
| [Three Bedroom <span aria-hidden="true">↗</span>](https://www.lakehouselps.com/floor-plans/apartments?three_bed=3){:target="_blank" rel="noopener noreferrer"} | {{ rent["3brCount"] }} | ${{ rent.AvgRent_3BR }} {% if rent.Trend_3BR == "Up" %}🔼{% elsif rent.Trend_3BR == "Down" %}🔽{% else %}➡️{% endif %} |

<script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>

## Monthly market trends

*Monthly averages smooth the daily noise*

<div class="monthly-chart-grid">
  <section>
    <h3>Average rent</h3>
    <div class="monthly-trend-chart-container">
      <canvas id="monthlyRentChart" aria-label="Lakehouse monthly average rent by bedroom count"></canvas>
    </div>
  </section>

  <section>
    <h3>Average inventory</h3>
    <div class="monthly-trend-chart-container">
      <canvas id="monthlyInventoryChart" aria-label="Lakehouse monthly average listed inventory by bedroom count"></canvas>
    </div>
  </section>

  <section>
    <h3>Average immediate availability</h3>
    <div class="monthly-trend-chart-container">
      <canvas id="monthlyAvailableChart" aria-label="Lakehouse monthly average immediate availability by bedroom count"></canvas>
    </div>
  </section>
</div>

<script>
  const monthlyData = {{ site.data.lakehouseMonthlyTrio | jsonify }};

  const seriesLabels = {
    '0.0': 'Studio',
    '1.0': '1 Bedroom',
    '1.5': '1 Bed + Den',
    '2.0': '2 Bedroom',
    '3.0': '3+ Bedroom',
    'Total': 'Total'
  };
  const seriesOrder = ['0.0', '1.0', '1.5', '2.0', '3.0', 'Total'];
  const palette = {
    '0.0': '#9467bd',
    '1.0': '#2563eb',
    '1.5': '#16a34a',
    '2.0': '#ea580c',
    '3.0': '#dc2626',
    'Total': '#111827'
  };

  const monthLabels = Array.from(new Set(
    monthlyData.map(row => row.Month.slice(0, 7))
  )).sort();

  function monthDisplay(month) {
    const [year, monthNumber] = month.split('-');
    return new Date(Number(year), Number(monthNumber) - 1, 1)
      .toLocaleDateString(undefined, { month: 'short', year: 'numeric' });
  }

  function makeDatasets(field) {
    return seriesOrder
      .filter(series => monthlyData.some(row => row.Series === series))
      .map(series => {
        const valuesByMonth = new Map(
          monthlyData
            .filter(row => row.Series === series)
            .map(row => [row.Month.slice(0, 7), row[field]])
        );

        return {
          label: seriesLabels[series] || series,
          data: monthLabels.map(month => valuesByMonth.has(month) ? valuesByMonth.get(month) : null),
          borderColor: palette[series],
          backgroundColor: palette[series],
          borderWidth: 2,
          pointRadius: 2,
          pointHoverRadius: 5,
          tension: 0.2,
          cubicInterpolationMode: 'monotone',
          spanGaps: true
        };
      });
  }

  function makeChart(canvasId, field, axisTitle, currency, beginAtZero) {
    new Chart(document.getElementById(canvasId), {
      type: 'line',
      data: {
        labels: monthLabels,
        datasets: makeDatasets(field)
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
                return monthDisplay(items[0].label);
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
            title: { display: true, text: 'Month' },
            ticks: {
              callback(value, index) {
                return monthDisplay(monthLabels[index]);
              },
              maxTicksLimit: 12
            }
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

  makeChart('monthlyRentChart', 'AverageRent', 'Average monthly rent', true, false);
  makeChart('monthlyInventoryChart', 'AverageInventory', 'Average monthly listed units', false, true);
  makeChart('monthlyAvailableChart', 'AverageAvailable', 'Average monthly immediate availability', false, true);
</script>

<style>
  .monthly-chart-grid {
    display: grid;
    gap: 24px;
  }

  .monthly-chart-grid section {
    min-width: 0;
  }

  .monthly-chart-grid h3 {
    margin-bottom: 10px;
  }

  .monthly-trend-chart-container {
    width: 100%;
    height: 440px;
  }

  .monthly-trend-chart-container canvas {
    width: 100% !important;
    height: 100% !important;
  }

  @media (min-width: 760px) {
    .monthly-chart-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .monthly-chart-grid section:last-child {
      grid-column: 1 / -1;
    }
  }

  @media (max-width: 700px) {
    .monthly-trend-chart-container {
      height: 380px;
    }
  }
</style>

Site content generated on {{ site.time }} with data that was last refreshed on {{ rent.dataAsOf }}.
