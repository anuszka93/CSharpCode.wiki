        public void ShowWaitForm(string description)
        {
            splashScreenManagerWaiting.ShowWaitForm();
            splashScreenManagerWaiting.SetWaitFormDescription(description);
        }

        public void CloseWaitForm()
        {
            if (splashScreenManagerWaiting.IsSplashFormVisible)
            {
                splashScreenManagerWaiting.CloseWaitForm();
            }
        }