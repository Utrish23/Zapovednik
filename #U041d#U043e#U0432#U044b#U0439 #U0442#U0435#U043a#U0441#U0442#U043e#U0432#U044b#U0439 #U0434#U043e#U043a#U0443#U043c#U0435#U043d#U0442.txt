document.addEventListener('DOMContentLoaded', () => {
    const formations = [
        'Навагирская свита',
        'Свита Сукко',
        'Снегуревская свита',
        'Васильевская свита',
        'Лихтеревская свита',
        'Свита Мысхако',
        'Куниковская свита',
        'Четвертичная система'
    ];

    const areas = [49, 15, 4, 6, 1, 3, 4, 14];
    const chartColors = [
        '#2c7fb8', '#41b6c4', '#a1dab4', '#ffffcc',
        '#fed976', '#fd8d3c', '#f03b20', '#bd0026'
    ];

    const rasterImage = document.getElementById('rasterImage');
    const imageModal = document.getElementById('imageModal');
    const imageModalImg = document.getElementById('imageModalImg');
    const imageModalCaption = document.getElementById('imageModalCaption');
    const imageModalClose = document.getElementById('imageModalClose');

    const doughnutBtn = document.getElementById('doughnutBtn');
    const barBtn = document.getElementById('barBtn');
    const chartCanvas = document.getElementById('geologyChart');

    let chartInstance = null;
    let currentChartType = 'doughnut';

    function updateRasterImage(src, title) {
        if (!rasterImage) return;
        rasterImage.src = src;
        rasterImage.alt = title;
        rasterImage.title = `${title} — нажмите для увеличения`;
    }

    function openImageModal() {
        if (!imageModal || !imageModalImg || !rasterImage) return;
        imageModalImg.src = rasterImage.src;
        imageModalImg.alt = rasterImage.alt;
        imageModalCaption.textContent = rasterImage.title.replace(' — нажмите для увеличения', '');
        imageModal.hidden = false;
        document.body.classList.add('modal-open');
    }

    function closeImageModal() {
        if (!imageModal) return;
        imageModal.hidden = true;
        document.body.classList.remove('modal-open');
        if (imageModalImg) {
            imageModalImg.src = '';
            imageModalImg.alt = '';
        }
    }

    if (rasterImage) {
        updateRasterImage(rasterImage.getAttribute('src'), 'Геологическое строение');
        rasterImage.addEventListener('click', openImageModal);
    }

    if (imageModalClose) {
        imageModalClose.addEventListener('click', closeImageModal);
    }

    if (imageModal) {
        imageModal.addEventListener('click', (event) => {
            if (event.target === imageModal) {
                closeImageModal();
            }
        });
    }

    document.addEventListener('keydown', (event) => {
        if (event.key === 'Escape' && imageModal && !imageModal.hidden) {
            closeImageModal();
        }
    });

    function renderChart(type) {
        if (!chartCanvas || typeof Chart === 'undefined') return;
        const ctx = chartCanvas.getContext('2d');
        if (!ctx) return;

        if (chartInstance) {
            chartInstance.destroy();
        }

        chartInstance = new Chart(ctx, {
            type,
            data: {
                labels: formations,
                datasets: [{
                    data: areas,
                    backgroundColor: chartColors,
                    borderWidth: 1,
                    ...(type === 'bar' ? { borderRadius: 8, barPercentage: 0.72 } : {})
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: type === 'doughnut' ? 'right' : 'top',
                        labels: {
                            font: { size: 11 },
                            boxWidth: 12
                        }
                    },
                    tooltip: {
                        callbacks: {
                            label: (context) => {
                                const value = context.raw;
                                const total = areas.reduce((sum, item) => sum + item, 0);
                                const percent = ((value / total) * 100).toFixed(1);
                                return `${context.label}: ${value} км² (${percent}%)`;
                            }
                        }
                    }
                },
                scales: type === 'bar' ? {
                    y: {
                        beginAtZero: true,
                        title: {
                            display: true,
                            text: 'Площадь (км²)'
                        }
                    },
                    x: {
                        ticks: {
                            maxRotation: 35,
                            minRotation: 25,
                            autoSkip: true
                        }
                    }
                } : {}
            }
        });
    }

    function setChartType(type) {
        if (currentChartType === type) return;
        currentChartType = type;
        doughnutBtn?.classList.toggle('active', type === 'doughnut');
        barBtn?.classList.toggle('active', type === 'bar');
        renderChart(type);
    }

    if (doughnutBtn && barBtn) {
        doughnutBtn.addEventListener('click', () => setChartType('doughnut'));
        barBtn.addEventListener('click', () => setChartType('bar'));
        renderChart(currentChartType);
    }
});
