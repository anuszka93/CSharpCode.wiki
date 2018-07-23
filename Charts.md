  public static void createChartBar(ChartControl chart, DataTable dt, string argument, string value, string axName, string ayName)
        {
            chart.AnimationStartMode = ChartAnimationMode.OnDataChanged;

            Series series = new Series("Series1", ViewType.Bar);
            chart.Series.Add(series);
            series.DataSource = dt;
            series.ArgumentScaleType = ScaleType.Qualitative;
            series.ArgumentDataMember = argument;
            series.ValueScaleType = ScaleType.Numerical;
            series.ValueDataMembers.AddRange(new string[] { value });

            ((BarSeriesView)series.View).BarWidth = 0.3;
            ((SideBySideBarSeriesView)series.View).ColorEach = true;

            axisOptions(chart, axName, ayName);
            AddAnimationOnDataChanges(series);
        }

        public static void createChartTwoBars(ChartControl chart, DataTable dt, string argument, string value1, string value2, string axName, string ayName)
        {
            chart.AnimationStartMode = ChartAnimationMode.OnDataChanged;

            Series series1 = new Series(value1, ViewType.Bar);
            chart.Series.Add(series1);
            series1.DataSource = dt;
            series1.ArgumentScaleType = ScaleType.Qualitative;
            series1.ArgumentDataMember = argument;
            series1.ValueScaleType = ScaleType.Numerical;
            series1.ValueDataMembers.AddRange(new string[] { value1 });

            Series series2 = new Series(value2, ViewType.Bar);
            chart.Series.Add(series2);
            series2.DataSource = dt;
            series2.ArgumentScaleType = ScaleType.Qualitative;
            series2.ArgumentDataMember = argument;
            series2.ValueScaleType = ScaleType.Numerical;
            series2.ValueDataMembers.AddRange(new string[] { value2 });

            ((BarSeriesView)series1.View).BarWidth = 0.3;
            ((BarSeriesView)series2.View).BarWidth = 0.3;

            axisOptions(chart, axName, ayName);
            AddAnimationOnDataChanges(series1);
            AddAnimationOnDataChanges(series2);
        }

        public static void createChartStackedBar(ChartControl chart, DataTable dt, String argument, String value, String segment, String axName, String ayName)
        {
                chart.AnimationStartMode = ChartAnimationMode.OnDataChanged;
                chart.DataSource = dt;

                Series series1 = new Series("Dopuszczalne", ViewType.StackedBar);                
                series1.ArgumentScaleType = ScaleType.Qualitative;
                series1.ArgumentDataMember = argument;
                series1.ValueScaleType = ScaleType.Numerical;
                series1.ValueDataMembers.AddRange(new string[] { value });

                Series series2 = new Series("Ponad", ViewType.StackedBar);
                series2.ArgumentScaleType = ScaleType.Qualitative;
                series2.ArgumentDataMember = argument;
                series2.ValueScaleType = ScaleType.Numerical;
                series2.ValueDataMembers.AddRange(new string[] { segment });

                chart.Series.AddRange(new Series[] { series1, series2 });

                ((StackedBarSeriesView)series1.View).BarWidth = 0.3;
                ((StackedBarSeriesView)series2.View).BarWidth = 0.3;
                ((XYDiagram)chart.Diagram).EnableAxisXZooming = true;

                axisOptions(chart, axName, ayName);
                AddAnimationOnDataChanges(series1);

        }

        public static void createChartPie(ChartControl chart, Series series)
        {
            chart.AnimationStartMode = ChartAnimationMode.OnDataChanged;
            chart.Series.Add(series);
            series.Label.TextPattern = "{A}: {VP:p0}";

            ((PieSeriesLabel)series.Label).Position = PieSeriesLabelPosition.TwoColumns;
            // Detect overlapping of series labels.
            ((PieSeriesLabel)series.Label).ResolveOverlappingMode = ResolveOverlappingMode.Default;
            // Access the view-type-specific options of the series.
            PieSeriesView myView = (PieSeriesView)series.View;
            // Show a title for the series.
            myView.Titles.Add(new SeriesTitle());
            myView.Titles[0].Text = series.Name;

            // Specify a data filter to explode points.
            myView.ExplodedPointsFilters.Add(new SeriesPointFilter(SeriesPointKey.Value_1, DataFilterCondition.GreaterThanOrEqual, 9));
            myView.ExplodedPointsFilters.Add(new SeriesPointFilter(SeriesPointKey.Argument, DataFilterCondition.NotEqual, "Others"));
            myView.ExplodeMode = PieExplodeMode.UseFilters;
            myView.ExplodedDistancePercentage = 5;
            myView.RuntimeExploding = true;
            myView.HeightToWidthRatio = 1;

            // Hide the legend (if necessary).
            chart.Legend.Visibility = DevExpress.Utils.DefaultBoolean.False;

            AddAnimationOnDataChanges(series);
        }

        //robocze!!!!!!!!
        public static void CreatePointChart(ChartControl pointChart, DataTable seriesTable)
        {
            Series series1 = new Series("Series 1", ViewType.Point);

            // Set the numerical argument scale type for the series,
            // as it is qualitative, by default.
            series1.ArgumentScaleType = ScaleType.Numerical;
      

            series1.ValueScaleType = ScaleType.DateTime;



            // Add points to it.

            foreach (DataRow row in seriesTable.Rows)
            {

                series1.Points.Add(new SeriesPoint(row["IdShop"], row["DateEndComm"]));

            }

            // Add the series to the chart.
            pointChart.Series.Add(series1);

            // Access the view-type-specific options of the series.
            PointSeriesView myView1 = (PointSeriesView)series1.View;
            myView1.PointMarkerOptions.Kind = MarkerKind.Circle;
            myView1.PointMarkerOptions.StarPointCount = 3;
            myView1.PointMarkerOptions.Size = 12;

            // Access the type-specific options of the diagram.
            ((XYDiagram)pointChart.Diagram).EnableAxisXZooming = true;

            // Hide the legend (if necessary).
            pointChart.Legend.Visible = false;

            // Add a title to the chart (if necessary).
            pointChart.Titles.Add(new ChartTitle());
            //pointChart.Titles[0].Text = "A Point Chart";


            //XYDiagram diagram = (XYDiagram)pointChart.Diagram;

            //diagram.AxisY.Label.TextPattern = "dd-MM-yyyy HH:mm:ss";

        }



        public static void CreateLineChart(ChartControl lineChart, Series points, string axName, string ayName)
        {
            lineChart.Series.Add(points);

            // Access the view-type-specific options of the series.
            ((LineSeriesView)points.View).LineMarkerOptions.Kind = MarkerKind.Circle;
            ((LineSeriesView)points.View).LineStyle.DashStyle = DashStyle.Solid;
            ((LineSeriesView)points.View).Color = Color.Green;

            // Access the type-specific options of the diagram.
            ((XYDiagram)lineChart.Diagram).EnableAxisXZooming = true;

            // Hide the legend (if necessary).
            lineChart.Legend.Visible =false;

            axisOptions(lineChart, axName, ayName);

        }


        private static void AddAnimationOnDataChanges(Series series)
        {
            LineSeriesView view = series.View as LineSeriesView;
            if (view != null)
            {
                view.SeriesAnimation = new XYSeriesUnwindAnimation
                {
                    //Duration = TimeSpan.FromSeconds(15),
                    Direction = AnimationDirection.FromBottom
                };
            }
        }

        public static void AddConstantLineToChart(ChartControl chart, int number, bool ifTitle, string title)
        {
            // Cast the chart's diagram to the XYDiagram type, to access its axes.
            XYDiagram diagram = (XYDiagram)chart.Diagram;

            diagram.AxisY.ConstantLines.Clear();

            // Create a constant line.
            ConstantLine constantLine1 = new ConstantLine("Constant Line 1");
            diagram.AxisY.ConstantLines.Add(constantLine1);

            // Define its axis value.
            constantLine1.AxisValue = number;

            // Customize the behavior of the constant line.
            constantLine1.Visible = true;
            constantLine1.ShowInLegend = true;
            constantLine1.LegendText = "Some Threshold";
            constantLine1.ShowBehind = false;

            // Customize the constant line's title.
            constantLine1.Title.Visible = ifTitle;
            constantLine1.Title.Text = title;
            constantLine1.Title.TextColor = Color.Red;
           // constantLine1.Title.Antialiasing = false;
            constantLine1.Title.Font = new Font("Tahoma", 13, FontStyle.Bold);
           // constantLine1.Title.ShowBelowLine = true;
            constantLine1.Title.Alignment = ConstantLineTitleAlignment.Far;

            // Customize the appearance of the constant line.
            constantLine1.Color = Color.Red;
            constantLine1.LineStyle.DashStyle = DashStyle.Dash;
            constantLine1.LineStyle.Thickness = 2;
        }

        //public static void ClearConstantLinesOnCharts(ChartControl chart)
        //{
        //    XYDiagram diagram = (XYDiagram)chart.Diagram;
        //    diagram.AxisY.ConstantLines.Clear();
        //}

        private static void axisOptions(ChartControl chart, String axName, String ayName)
        {

            XYDiagram diagram = (XYDiagram)chart.Diagram;
            diagram.AxisY.Visibility = DevExpress.Utils.DefaultBoolean.True;
            diagram.AxisX.Title.Text = axName;
            diagram.AxisX.Title.Visibility = DevExpress.Utils.DefaultBoolean.True;
            diagram.AxisY.Title.Text = ayName;
            diagram.AxisY.Title.Visibility = DevExpress.Utils.DefaultBoolean.True;

            chart.Legend.Visibility = DevExpress.Utils.DefaultBoolean.False;
          
            // scroll bar
            diagram.EnableAxisXScrolling = true;
            diagram.EnableAxisXZooming = true;
            diagram.ScrollingOptions.UseScrollBars = true;
            diagram.ZoomingOptions.UseMouseWheel = true;
        }