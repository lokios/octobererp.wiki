- Dynamically add report widgets to user dashboard
- Widget should support html as well as php contents
- Add permission to manage widgets

- Widget Property is set by all active custom widgets saved in database

- Report widget permission set to manage : Access to manage custom widgets


- DB Updates

--
-- Table structure for table `olabs_widgets_reportwidgets`
--

CREATE TABLE `olabs_widgets_reportwidgets` (
  `id` int(10) UNSIGNED NOT NULL,
  `name` varchar(255) COLLATE utf8_unicode_ci DEFAULT NULL,
  `description` text COLLATE utf8_unicode_ci,
  `status` tinyint(1) DEFAULT NULL,
  `content` text COLLATE utf8_unicode_ci,
  `created_at` timestamp NULL DEFAULT NULL,
  `updated_at` timestamp NULL DEFAULT NULL,
  `deleted_at` timestamp NULL DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COLLATE=utf8_unicode_ci;

--
-- Indexes for dumped tables
--

--
-- Indexes for table `olabs_widgets_reportwidgets`
--
ALTER TABLE `olabs_widgets_reportwidgets`
  ADD PRIMARY KEY (`id`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `olabs_widgets_reportwidgets`
--
ALTER TABLE `olabs_widgets_reportwidgets`
  MODIFY `id` int(10) UNSIGNED NOT NULL AUTO_INCREMENT;

Screens :
Fig 1) Manage Custom Report Widget
![Custom Widget 1.png](https://github.com/lokios/octobererp/blob/master/plugins/olabs/widgets/docs/Custom%20Widget%201.png)

Fig 2) Add/Edit Report Widget
![Custom Widget 2.png](https://github.com/lokios/octobererp/blob/master/plugins/olabs/widgets/docs/Custom%20Widget%202.png)


Fig 3) On Dashboard click manage widget > Add widget
![Custom Widget 3.png](https://github.com/lokios/octobererp/blob/master/plugins/olabs/widgets/docs/Custom%20Widget%203.png)


Fig 4) After adding custom widget module
![Custom Widget 4.png](https://github.com/lokios/octobererp/blob/master/plugins/olabs/widgets/docs/Custom%20Widget%204.png)


Fig 5) Added 2 custom widgets on dashboard
![Custom Widget 5.png](https://github.com/lokios/octobererp/blob/master/plugins/olabs/widgets/docs/Custom%20Widget%205.png)

