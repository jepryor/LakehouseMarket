---
layout: default
title: Lakehouse Market Summary
---
{% assign rent = site.data.rent.first %}

# Today's Summary

Lakehouse is currently advertising **{{ rent.TotalListings }}** apartments with **{{ rent.AvailableNow }}** available for immediate occupancy. The vacancy rate is {{ rent.pctVacant }}%.

| Bedrooms | Available | Average Rent |
|:----------|---------:|------------:|
| Studio | {{ rent.StudioCount }} | ${{ rent.AvgRent_0BR }} |
| One Bedroom | {{ rent["1brCount"] }} | ${{ rent.AvgRent_1BR }} |
| One Bedroom + Den | {{ rent["1brDenCount"] }} | ${{ rent.AvgRent_1BRDen }} |
| Two Bedroom | {{ rent["2brCount"] }} | ${{ rent.AvgRent_2BR }} |
| Three Bedroom | {{ rent["3brCount"] }} | ${{ rent.AvgRent_3BR }} |

## Lakehouse bedroom inventory trend

<div class="bedroom-trend-chart-container">
  <canvas id="bedroomTrendChart" aria-label="Lakehouse apartment inventory trend by bedroom count"></canvas>
</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>

<script>
  const chartData = {{ site.data.lakehouseBedroomTrend | jsonify }};

  const seriesLabels = {
    '0.0': 'Studio',
    '1.0': '1 Bedroom',
    '1.5': '1.5 Bedroom',
    '2.0': '2 Bedroom',
    '3.0': '3+ Bedroom',
    'Total': 'Total'
  };
  const seriesOrder = ['0.0', '1.0', '1.5', '2.0', '3.0', 'Total'];

  const dateSet = new Set(chartData.map(row => row.SnapshotDay.slice(0, 10)));
  const labels = Array.from(dateSet).sort();

  const palette = {
    '0.0': '#9467bd',
    '1.0': '#2563eb',
    '1.5': '#16a34a',
    '2.0': '#ea580c',
    '3.0': '#dc2626',
    'Total': '#111827'
  };

  const datasets = seriesOrder
    .filter(series => chartData.some(row => row.Series === series))
    .map(series => {
      const valuesByDate = new Map(
        chartData
          .filter(row => row.Series === series)
          .map(row => [row.SnapshotDay.slice(0, 10), row.Inventory])
      );

      return {
        label: seriesLabels[series] || series,
        data: labels.map(date => valuesByDate.has(date) ? valuesByDate.get(date) : null),
        borderColor: palette[series],
        backgroundColor: palette[series],
        borderWidth: 2,
        pointRadius: 0,
        pointHoverRadius: 4,
        tension: 0.22,
        cubicInterpolationMode: 'monotone',
        decimation: {
          enabled: true,
          algorithm: 'lttb',
          samples: 180
        },
        spanGaps: true
      };
    });

  new Chart(document.getElementById('bedroomTrendChart'), {
    type: 'line',
    data: { labels, datasets },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      interaction: { mode: 'index', intersect: false },
      plugins: {
        legend: { display: true, position: 'top' },
        tooltip: {
          callbacks: {
            title(items) {
              return new Date(`${items[0].label}T00:00:00`).toLocaleDateString();
            }
          }
        }
      },
      scales: {
        x: {
          title: { display: true, text: 'Snapshot date' },
          ticks: { maxTicksLimit: 12 }
        },
        y: {
          beginAtZero: true,
          title: { display: true, text: 'Available apartments' }
        }
      }
    }
  });
</script>

<style>
  .bedroom-trend-chart-container {
    width: 100%;
    height: 600px;
  }

  #bedroomTrendChart {
    width: 100% !important;
    height: 100% !important;
  }

  @media (max-width: 700px) {
    .bedroom-trend-chart-container { height: 500px; }
  }
</style>

Site content generated on {{ site.time }} with data that was last refreshed on {{ rent.dataAsOf }}.
