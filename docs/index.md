---
layout: default
title: Lakehouse Market Summary
---
{% assign rent = site.data.currentSummary.first %}

# Today's Summary

Lakehouse is currently advertising **{{ rent.TotalListings }}** apartments with **{{ rent.AvailableNow }}** available for immediate occupancy. The vacancy rate is {{ rent.pctVacant }}%.

| Bedrooms | Available | Average Rent / 30-Day Trend |
|:----------|---------:|---------------------:|
| Studio | {{ rent.StudioCount }} | ${{ rent.AvgRent_0BR }} {% if rent.Trend_0BR == "Up" %}🔼{% elsif rent.Trend_0BR == "Down" %}🔽{% else %}➡️{% endif %} |
| One Bedroom | {{ rent["1brCount"] }} | ${{ rent.AvgRent_1BR }} {% if rent.Trend_1BR == "Up" %}🔼{% elsif rent.Trend_1BR == "Down" %}🔽{% else %}➡️{% endif %} |
| One Bedroom + Den | {{ rent["1brDenCount"] }} | ${{ rent.AvgRent_1BRDen }} {% if rent.Trend_1BRDen == "Up" %}🔼{% elsif rent.Trend_1BRDen == "Down" %}🔽{% else %}➡️{% endif %} |
| Two Bedroom | {{ rent["2brCount"] }} | ${{ rent.AvgRent_2BR }} {% if rent.Trend_2BR == "Up" %}🔼{% elsif rent.Trend_2BR == "Down" %}🔽{% else %}➡️{% endif %} |
| Three Bedroom | {{ rent["3brCount"] }} | ${{ rent.AvgRent_3BR }} {% if rent.Trend_3BR == "Up" %}🔼{% elsif rent.Trend_3BR == "Down" %}🔽{% else %}➡️{% endif %} |

<script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>

## Lakehouse monthly average rent

*Monthly average listed rent*

<div class="price-trend-chart-container">
  <canvas id="priceTrendChart" aria-label="Lakehouse monthly average rent by bedroom count"></canvas>
</div>

<script>
  const priceData = {{ site.data.lakehouseMonthlyAverageRent | jsonify }};

  const priceSeriesLabels = {
    '0.0': 'Studio',
    '1.0': '1 Bedroom',
    '1.5': '1.5 Bedroom',
    '2.0': '2 Bedroom',
    '3.0': '3+ Bedroom',
    'Total': 'Total'
  };
  const priceSeriesOrder = ['0.0', '1.0', '1.5', '2.0', '3.0', 'Total'];

  const monthLabels = Array.from(new Set(
    priceData.map(row => row.Month.slice(0, 7))
  )).sort();

  const pricePalette = {
    '0.0': '#9467bd',
    '1.0': '#2563eb',
    '1.5': '#16a34a',
    '2.0': '#ea580c',
    '3.0': '#dc2626',
    'Total': '#111827'
  };

  const priceDatasets = priceSeriesOrder
    .filter(series => priceData.some(row => row.Series === series))
    .map(series => {
      const valuesByMonth = new Map(
        priceData
          .filter(row => row.Series === series)
          .map(row => [row.Month.slice(0, 7), row.AverageRent])
      );

      return {
        label: priceSeriesLabels[series] || series,
        data: monthLabels.map(month => valuesByMonth.has(month) ? valuesByMonth.get(month) : null),
        borderColor: pricePalette[series],
        backgroundColor: pricePalette[series],
        borderWidth: 2,
        pointRadius: 2,
        pointHoverRadius: 5,
        tension: 0.2,
        cubicInterpolationMode: 'monotone',
        spanGaps: true
      };
    });

  new Chart(document.getElementById('priceTrendChart'), {
    type: 'line',
    data: { labels: monthLabels, datasets: priceDatasets },
    options: {
      responsive: true,
      maintainAspectRatio: false,
      interaction: { mode: 'index', intersect: false },
      plugins: {
        legend: { display: true, position: 'top' },
        tooltip: {
          callbacks: {
            label(context) {
              return `${context.dataset.label}: $${context.parsed.y.toLocaleString()}`;
            },
            title(items) {
              const [year, month] = items[0].label.split('-');
              return new Date(Number(year), Number(month) - 1, 1)
                .toLocaleDateString(undefined, { month: 'long', year: 'numeric' });
            }
          }
        }
      },
      scales: {
        x: {
          title: { display: true, text: 'Month' },
          ticks: { maxTicksLimit: 12 }
        },
        y: {
          beginAtZero: false,
          title: { display: true, text: 'Average monthly rent' },
          ticks: {
            callback(value) { return `$${value.toLocaleString()}`; }
          }
        }
      }
    }
  });
</script>

<style>
  .price-trend-chart-container { width: 100%; height: 500px; }
  #priceTrendChart { width: 100% !important; height: 100% !important; }
  @media (max-width: 700px) {
    .price-trend-chart-container { height: 420px; }
  }
</style>

## Lakehouse bedroom inventory trend

*Daily listed units*

<div class="bedroom-trend-chart-container">
  <canvas id="bedroomTrendChart" aria-label="Lakehouse apartment inventory trend by bedroom count"></canvas>
</div>

<script>
  const chartData = {{ site.data.lakehouseInventoryAndAvailability | jsonify }};
  const seriesLabels = { '0.0': 'Studio', '1.0': '1 Bedroom', '1.5': '1.5 Bedroom', '2.0': '2 Bedroom', '3.0': '3+ Bedroom', 'Total': 'Total' };
  const seriesOrder = ['0.0', '1.0', '1.5', '2.0', '3.0', 'Total'];
  const labels = Array.from(new Set(chartData.map(row => row.SnapshotDay.slice(0, 10)))).sort();
  const palette = { '0.0': '#9467bd', '1.0': '#2563eb', '1.5': '#16a34a', '2.0': '#ea580c', '3.0': '#dc2626', 'Total': '#111827' };

  const datasets = seriesOrder
    .filter(series => chartData.some(row => row.Series === series))
    .map(series => {
      const valuesByDate = new Map(chartData.filter(row => row.Series === series).map(row => [row.SnapshotDay.slice(0, 10), row.Inventory]));
      return {
        label: seriesLabels[series] || series,
        data: labels.map(date => valuesByDate.has(date) ? valuesByDate.get(date) : null),
        borderColor: palette[series], backgroundColor: palette[series],
        borderWidth: 2, pointRadius: 0, pointHoverRadius: 4,
        tension: 0.22, cubicInterpolationMode: 'monotone', spanGaps: true,
        decimation: { enabled: true, algorithm: 'lttb', samples: 180 }
      };
    });

  new Chart(document.getElementById('bedroomTrendChart'), {
    type: 'line', data: { labels, datasets },
    options: {
      responsive: true, maintainAspectRatio: false,
      interaction: { mode: 'index', intersect: false },
      plugins: { legend: { display: true, position: 'top' } },
      scales: {
        x: { title: { display: true, text: 'Snapshot date' }, ticks: { maxTicksLimit: 12 } },
        y: { beginAtZero: true, title: { display: true, text: 'Listed apartments' } }
      }
    }
  });
</script>

<style>
  .bedroom-trend-chart-container { width: 100%; height: 600px; }
  #bedroomTrendChart { width: 100% !important; height: 100% !important; }
  @media (max-width: 700px) { .bedroom-trend-chart-container { height: 500px; } }
</style>

## Lakehouse immediate-vacancy trend

*Daily units immediately available*

<div class="vacancy-trend-chart-container">
  <canvas id="vacancyTrendChart" aria-label="Lakehouse immediate vacancy trend by bedroom count"></canvas>
</div>

<script>
  const vacancyData = {{ site.data.lakehouseInventoryAndAvailability | jsonify }};
  const vacancySeriesLabels = { '0.0': 'Studio', '1.0': '1 Bedroom', '1.5': '1.5 Bedroom', '2.0': '2 Bedroom', '3.0': '3+ Bedroom', 'Total': 'Total' };
  const vacancySeriesOrder = ['0.0', '1.0', '1.5', '2.0', '3.0', 'Total'];
  const vacancyLabels = Array.from(new Set(vacancyData.map(row => row.SnapshotDay.slice(0, 10)))).sort();
  const vacancyPalette = { '0.0': '#9467bd', '1.0': '#2563eb', '1.5': '#16a34a', '2.0': '#ea580c', '3.0': '#dc2626', 'Total': '#111827' };

  const vacancyDatasets = vacancySeriesOrder
    .filter(series => vacancyData.some(row => row.Series === series))
    .map(series => {
      const valuesByDate = new Map(vacancyData.filter(row => row.Series === series).map(row => [row.SnapshotDay.slice(0, 10), row.Available]));
      return {
        label: vacancySeriesLabels[series] || series,
        data: vacancyLabels.map(date => valuesByDate.has(date) ? valuesByDate.get(date) : null),
        borderColor: vacancyPalette[series], backgroundColor: vacancyPalette[series],
        borderWidth: 2, pointRadius: 0, pointHoverRadius: 4,
        tension: 0.22, cubicInterpolationMode: 'monotone', spanGaps: true,
        decimation: { enabled: true, algorithm: 'lttb', samples: 180 }
      };
    });

  new Chart(document.getElementById('vacancyTrendChart'), {
    type: 'line', data: { labels: vacancyLabels, datasets: vacancyDatasets },
    options: {
      responsive: true, maintainAspectRatio: false,
      interaction: { mode: 'index', intersect: false },
      plugins: { legend: { display: true, position: 'top' } },
      scales: {
        x: { title: { display: true, text: 'Snapshot date' }, ticks: { maxTicksLimit: 12 } },
        y: { beginAtZero: true, title: { display: true, text: 'Immediately available apartments' } }
      }
    }
  });
</script>

<style>
  .vacancy-trend-chart-container { width: 100%; height: 600px; }
  #vacancyTrendChart { width: 100% !important; height: 100% !important; }
  @media (max-width: 700px) { .vacancy-trend-chart-container { height: 500px; } }
</style>

Site content generated on {{ site.time }} with data that was last refreshed on {{ rent.dataAsOf }}.
