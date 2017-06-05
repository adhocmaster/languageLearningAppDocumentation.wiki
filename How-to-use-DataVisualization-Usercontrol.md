## UserControlReportVisualizer

# To open usercontrol

    private void Button_ShowGraphClicked(object sender, RoutedEventArgs e)
        {
            UserControlReportVisualizer ucReportVisualizer = new UserControlReportVisualizer();
            ucReportVisualizer.UserControlReportVisualizerLoadedEvent += ucReportVisualizer_UserControlReportVisualizerLoadedEvent;

            StackPanelUserControlPanelClose.Visibility = System.Windows.Visibility.Visible;
            UserControlPanel.Children.Add(ucReportVisualizer);

            DialogHost_UserControl.IsOpen = true;
    }

# To pass data to visualize
    void ucReportVisualizer_UserControlReportVisualizerLoadedEvent(object sender, EventArgs e)
        {
            UserControlReportVisualizer ucReportVisualizer = sender as UserControlReportVisualizer;
            
            //create a list through which usercontrol will draw graph. Here is a sample
            List<ReportData> reportData = new List<ReportData>();
            foreach (var item in DataSet)
	        {
                reportData.Add(new ReportData(){ 
                                                    YValue = item.mark, 
                                                    YDisplayName = CommonConverter.ConvertMarkToGrade(item.mark),
                                                    XDisplayName = CommonConverter.ConvertDateTimeToShortDateTime( Convert.ToDateTime(item.createdDate))
                                                });
		 
	        }
          //ucReportVisualizer.SetData("Report title","Column title","X axis title","Y axis title", Y axis min value, Y axis max value, Report data list);
            ucReportVisualizer.SetData("Showing progress Graph for pronunciation","Grade","Date time","Mark", 0,100,reportData);
            ucReportVisualizer.UserControlReportVisualizerLoadedEvent -= ucReportVisualizer_UserControlReportVisualizerLoadedEvent;
    }

