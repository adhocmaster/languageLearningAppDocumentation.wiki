# in xaml page

    <materialDesign:DialogHost Grid.Row="1" IsOpen="False" 
                                    x:Name="DialogHost_StudyModuleContent"
                                    HorizontalAlignment="Stretch" VerticalAlignment="Stretch">
            <materialDesign:DialogHost.DialogContent>
                <Grid>
                    <Grid.RowDefinitions>
                        <RowDefinition Height="auto"/>
                        <RowDefinition Height="*"/>
                        <RowDefinition Height="auto"/>
                    </Grid.RowDefinitions>

                    <Grid x:Name="UserControlPanel" Grid.Row="1"/>
                    
                </Grid>
            </materialDesign:DialogHost.DialogContent>
        </materialDesign:DialogHost>


# in xaml.cs
### to open usercontrol in dialog

    private void OpenDetails()
    {
            //way-1
            UserControlWordDetails ucWordDetails = new UserControlWordDetails();
            or
            //way-2
            UserControlWordDetails ucWordDetails = new UserControlWordDetails(wordId);


            ucWordDetails.UserControlWordDetailsLoadedEvent += ucWordList_UserControlWordDetailsLoadedEvent;
            ucWordDetails.UserControlWordDetailsCloseEvent += ucWordDetails_UserControlWordDetailsCloseEvent;
            UserControlPanel.Children.Add(ucWordDetails);

            DialogHost_StudyModuleContent.IsOpen = true;
    }

### after usercontrol loaded pass parameter through SetData method
    private void ucWordList_UserControlWordDetailsLoadedEvent(object sender, EventArgs e)
        {
            UserControlWordDetails ucWordDetails = sender as UserControlWordDetails;

            var vm = (viewModel as StudyModuleManagementViewModel);

            //if chose way-1
            ucWordDetails.SetData(vm.SelectedContent.id, vm.wordService, vm.mediaService);
            else
            //if chose way-2
            ucWordDetails.SetData(vm.wordService, vm.mediaService);


            ucWordDetails.UserControlWordDetailsLoadedEvent -= ucWordList_UserControlWordDetailsLoadedEvent;
        }

### while closing usercontrol in dialog

        void ucWordDetails_UserControlWordDetailsCloseEvent(object sender, EventArgs e)
        {
            ucWordDetails.UserControlWordDetailsCloseEvent -= ucWordDetails_UserControlWordDetailsCloseEvent;

            DialogHost_StudyModuleContent.IsOpen = false;
        }

