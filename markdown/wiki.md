# Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`define `[`AbGetABW`](#_ph_widgets_func_8h_1a27b25f95db1921b68b93fa4d2e2390de)            | 
`define `[`AbGetABWS`](#_ph_widgets_func_8h_1a2a8da46795f3240639ce7a3f094fb1d7)            | 
`define `[`forever`](#code__extensions_8h_1a8c25998f80abf59bbbc3fd3011d8bba6)            | 
`define `[`__has_feature`](#code__extensions_8h_1af989845e24678c452b9222afdac95e7f)            | 
`define `[`nullptr`](#code__extensions_8h_1ab979d9d4b4923f7c54d6caa6e1a61936)            | 
`define `[`CONCATENATE`](#code__extensions_8h_1a5617b2cffb7277a1386c6d22cc0ed458)            | 
`define `[`CONCATENATE1`](#code__extensions_8h_1a720b19e8da7888c44f8967645746461a)            | 
`define `[`CONCATENATE2`](#code__extensions_8h_1a51db04648044828a15b0ed085158e3e5)            | 
`define `[`STATIC_ASSERT`](#code__extensions_8h_1a4fb984a6b42d864a6ad0f60cfcdf3c3a)            | 
`define `[`static_assert`](#code__extensions_8h_1a92da053d05db23c922b5f4184f22bff3)            | 
`define `[`countof`](#code__extensions_8h_1ad95c8ecaa04eb417c1ddd2e7cee88053)            | 
`public std::map< PtWidget_t *, int > & `[`ABW`](#_widget_8cpp_1a49f2063170e6dac68e7b7499bbaf903f)`()`            | 
`public std::vector< std::set< PtWidget_t * > > & `[`ABN`](#_widget_8cpp_1aad4fdb0b38be1bab9467010c9d71f60a)`()`            | 
`public std::set< PtWidget_t * > & `[`ValidWidgets`](#_widget_8cpp_1abcbcaae912e2cf8434d833241d89eb6a)`()`            | 
`public int `[`RemoveValidWidget`](#_widget_8cpp_1a4fe4e18f1568e0071ccb51eb25c945ef)`(PtWidget_t * wdg,void *,PtCallbackInfo_t *)`            | 
`public void `[`AddDestroyedLink`](#_widget_8cpp_1af1660691ee50c295f9817f3fc9a5a9cc)`(PtWidget_t * wdg,int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback)`            | 
`namespace `[`cppproperties`](#namespacecppproperties) | 
`namespace `[`cppproperties::detail`](#namespacecppproperties_1_1detail) | 
`namespace `[`detail`](#namespacedetail) | 
`namespace `[`phevents`](#namespacephevents) | 
`namespace `[`phevents::detail`](#namespacephevents_1_1detail) | 
`namespace `[`PhWidgets`](#namespace_ph_widgets) | 
`namespace `[`PhWidgets::detail`](#namespace_ph_widgets_1_1detail) | 
`namespace `[`PhWidgets::detail::def_help`](#namespace_ph_widgets_1_1detail_1_1def__help) | 
`namespace `[`PhWidgets::detail::def_orig`](#namespace_ph_widgets_1_1detail_1_1def__orig) | 
`namespace `[`PhWidgets::detail::flag_detail`](#namespace_ph_widgets_1_1detail_1_1flag__detail) | 
`namespace `[`std`](#namespacestd) | 
`namespace `[`std::detail`](#namespacestd_1_1detail) | 
`namespace `[`std::details`](#namespacestd_1_1details) | 
`namespace `[`std::mystd`](#namespacestd_1_1mystd) | 
`namespace `[`stdex`](#namespacestdex) | 
`class `[`cppproperties::property< ValueT, detail::property_flag::ro >::bind`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind) | 
`class `[`cppproperties::property< ValueT, detail::property_flag::rw >::bind`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind) | 
`class `[`cppproperties::property< ValueT, detail::property_flag::wo >::bind`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind) | 
`class `[`phevents::phevent::bind`](#classphevents_1_1phevent_1_1bind) | 
`class `[`phevents::phevent::callback_container`](#classphevents_1_1phevent_1_1callback__container) | 
`class `[`phevents::phevent::ph_callback_t::cb_with_data`](#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data) | 
`class `[`nullptr_t`](#classnullptr__t) | 
`class `[`phevents::phevent::ph_callback_t`](#classphevents_1_1phevent_1_1ph__callback__t) | 
`class `[`PhWidgets::Widget::phwidgets_event`](#class_ph_widgets_1_1_widget_1_1phwidgets__event) | 
`struct `[`nullptr_t::_nat`](#structnullptr__t_1_1__nat) | 
`struct `[`PhWidgets::detail::def_help::Define::Alloc`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_alloc) | 
`struct `[`PhWidgets::Widget::ArgArea`](#struct_ph_widgets_1_1_widget_1_1_arg_area) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgArea`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_area) | 
`struct `[`PhWidgets::Container::ThisArgs::ArgBool`](#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_bool) | 
`struct `[`PhWidgets::OnOffButton::ThisArgs::ArgBool`](#struct_ph_widgets_1_1_on_off_button_1_1_this_args_1_1_arg_bool) | 
`struct `[`PhWidgets::OnOffButton::ArgBool`](#struct_ph_widgets_1_1_on_off_button_1_1_arg_bool) | 
`struct `[`PhWidgets::Basic::ThisArgs::ArgChar`](#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_char) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgChar`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_char) | 
`struct `[`PhWidgets::Label::ArgChar`](#struct_ph_widgets_1_1_label_1_1_arg_char) | 
`struct `[`PhWidgets::Basic::ArgChar`](#struct_ph_widgets_1_1_basic_1_1_arg_char) | 
`struct `[`PhWidgets::Label::ArgColor`](#struct_ph_widgets_1_1_label_1_1_arg_color) | 
`struct `[`PhWidgets::Widget::ArgColor`](#struct_ph_widgets_1_1_widget_1_1_arg_color) | 
`struct `[`PhWidgets::Button::ThisArgs::ArgColor`](#struct_ph_widgets_1_1_button_1_1_this_args_1_1_arg_color) | 
`struct `[`PhWidgets::Button::ArgColor`](#struct_ph_widgets_1_1_button_1_1_arg_color) | 
`struct `[`PhWidgets::Basic::ThisArgs::ArgColor`](#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_color) | 
`struct `[`PhWidgets::ToggleButton::ThisArgs::ArgColor`](#struct_ph_widgets_1_1_toggle_button_1_1_this_args_1_1_arg_color) | 
`struct `[`PhWidgets::Basic::ArgColor`](#struct_ph_widgets_1_1_basic_1_1_arg_color) | 
`struct `[`PhWidgets::ToggleButton::ArgColor`](#struct_ph_widgets_1_1_toggle_button_1_1_arg_color) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgColor`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_color) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgColor`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_color) | 
`struct `[`PhWidgets::Text::ThisArgs::ArgComplex`](#struct_ph_widgets_1_1_text_1_1_this_args_1_1_arg_complex) | 
`struct `[`PhWidgets::Text::ArgComplex`](#struct_ph_widgets_1_1_text_1_1_arg_complex) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgDim`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_dim) | 
`struct `[`PhWidgets::Widget::ArgDim`](#struct_ph_widgets_1_1_widget_1_1_arg_dim) | 
`struct `[`PhWidgets::NumericFloat::ThisArgs::ArgDoubleP`](#struct_ph_widgets_1_1_numeric_float_1_1_this_args_1_1_arg_double_p) | 
`struct `[`PhWidgets::NumericFloat::ArgDoubleP`](#struct_ph_widgets_1_1_numeric_float_1_1_arg_double_p) | 
`struct `[`PhWidgets::Container::ThisArgs::ArgInt`](#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_int) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgInt`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_int) | 
`struct `[`PhWidgets::Label::ArgInt`](#struct_ph_widgets_1_1_label_1_1_arg_int) | 
`struct `[`PhWidgets::NumericFloat::ThisArgs::ArgInt`](#struct_ph_widgets_1_1_numeric_float_1_1_this_args_1_1_arg_int) | 
`struct `[`PhWidgets::Container::ArgInt`](#struct_ph_widgets_1_1_container_1_1_arg_int) | 
`struct `[`PhWidgets::NumericFloat::ArgInt`](#struct_ph_widgets_1_1_numeric_float_1_1_arg_int) | 
`struct `[`PhWidgets::NumericInteger::ThisArgs::ArgInt`](#struct_ph_widgets_1_1_numeric_integer_1_1_this_args_1_1_arg_int) | 
`struct `[`PhWidgets::NumericInteger::ArgInt`](#struct_ph_widgets_1_1_numeric_integer_1_1_arg_int) | 
`struct `[`PhWidgets::Widget::ArgLong`](#struct_ph_widgets_1_1_widget_1_1_arg_long) | 
`struct `[`PhWidgets::Container::ThisArgs::ArgLong`](#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_long) | 
`struct `[`PhWidgets::Container::ArgLong`](#struct_ph_widgets_1_1_container_1_1_arg_long) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgLong`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_long) | 
`struct `[`PhWidgets::Basic::ArgPattern`](#struct_ph_widgets_1_1_basic_1_1_arg_pattern) | 
`struct `[`PhWidgets::Basic::ThisArgs::ArgPattern`](#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_pattern) | 
`struct `[`PhWidgets::Basic::ThisArgs::ArgPChar`](#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_p_char) | 
`struct `[`PhWidgets::Widget::ArgPChar`](#struct_ph_widgets_1_1_widget_1_1_arg_p_char) | 
`struct `[`PhWidgets::Label::ArgPChar`](#struct_ph_widgets_1_1_label_1_1_arg_p_char) | 
`struct `[`PhWidgets::Basic::ArgPChar`](#struct_ph_widgets_1_1_basic_1_1_arg_p_char) | 
`struct `[`PhWidgets::Numeric::ThisArgs::ArgPChar`](#struct_ph_widgets_1_1_numeric_1_1_this_args_1_1_arg_p_char) | 
`struct `[`PhWidgets::Numeric::ArgPChar`](#struct_ph_widgets_1_1_numeric_1_1_arg_p_char) | 
`struct `[`PhWidgets::Container::ThisArgs::ArgPChar`](#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_char) | 
`struct `[`PhWidgets::Container::ArgPChar`](#struct_ph_widgets_1_1_container_1_1_arg_p_char) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgPChar`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_p_char) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgPChar`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_char) | 
`struct `[`PhWidgets::Widget::ArgPCursorDef`](#struct_ph_widgets_1_1_widget_1_1_arg_p_cursor_def) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgPCursorDef`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_cursor_def) | 
`struct `[`PhWidgets::Container::ThisArgs::ArgPFillLayoutInfo`](#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_fill_layout_info) | 
`struct `[`PhWidgets::Container::ArgPFillLayoutInfo`](#struct_ph_widgets_1_1_container_1_1_arg_p_fill_layout_info) | 
`struct `[`PhWidgets::Widget::ArgPGridLayoutData`](#struct_ph_widgets_1_1_widget_1_1_arg_p_grid_layout_data) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgPGridLayoutData`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_grid_layout_data) | 
`struct `[`PhWidgets::Container::ThisArgs::ArgPGridLayoutInfo`](#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_grid_layout_info) | 
`struct `[`PhWidgets::Container::ArgPGridLayoutInfo`](#struct_ph_widgets_1_1_container_1_1_arg_p_grid_layout_info) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgPImage`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_p_image) | 
`struct `[`PhWidgets::Label::ArgPImage`](#struct_ph_widgets_1_1_label_1_1_arg_p_image) | 
`struct `[`PhWidgets::Button::ThisArgs::ArgPImage`](#struct_ph_widgets_1_1_button_1_1_this_args_1_1_arg_p_image) | 
`struct `[`PhWidgets::Button::ArgPImage`](#struct_ph_widgets_1_1_button_1_1_arg_p_image) | 
`struct `[`PhWidgets::Container::ThisArgs::ArgPLayoutDefinition`](#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_layout_definition) | 
`struct `[`PhWidgets::Container::ArgPLayoutDefinition`](#struct_ph_widgets_1_1_container_1_1_arg_p_layout_definition) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgPoint`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_point) | 
`struct `[`PhWidgets::Widget::ArgPoint`](#struct_ph_widgets_1_1_widget_1_1_arg_point) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgPRowLayoutData`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_row_layout_data) | 
`struct `[`PhWidgets::Widget::ArgPRowLayoutData`](#struct_ph_widgets_1_1_widget_1_1_arg_p_row_layout_data) | 
`struct `[`PhWidgets::Container::ThisArgs::ArgPRowLayoutInfo`](#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_row_layout_info) | 
`struct `[`PhWidgets::Container::ArgPRowLayoutInfo`](#struct_ph_widgets_1_1_container_1_1_arg_p_row_layout_info) | 
`struct `[`PhWidgets::Widget::ArgPVoid`](#struct_ph_widgets_1_1_widget_1_1_arg_p_void) | 
`struct `[`PhWidgets::Container::ThisArgs::ArgPVoid`](#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_void) | 
`struct `[`PhWidgets::Container::ArgPVoid`](#struct_ph_widgets_1_1_container_1_1_arg_p_void) | 
`struct `[`PhWidgets::Timer::ArgPVoid`](#struct_ph_widgets_1_1_timer_1_1_arg_p_void) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgPVoid`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_void) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgPWidget`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_p_widget) | 
`struct `[`PhWidgets::Label::ArgPWidget`](#struct_ph_widgets_1_1_label_1_1_arg_p_widget) | 
`struct `[`PhWidgets::Widget::ArgRect`](#struct_ph_widgets_1_1_widget_1_1_arg_rect) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgRect`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_rect) | 
`struct `[`PhWidgets::Label::ArgShort`](#struct_ph_widgets_1_1_label_1_1_arg_short) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgShort`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_short) | 
`struct `[`PhWidgets::Label::ArgSignedShort`](#struct_ph_widgets_1_1_label_1_1_arg_signed_short) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgSignedShort`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_signed_short) | 
`struct `[`PhWidgets::Compound::Arguments`](#struct_ph_widgets_1_1_compound_1_1_arguments) | 
`struct `[`PhWidgets::Widget::Arguments`](#struct_ph_widgets_1_1_widget_1_1_arguments) | 
`struct `[`PhWidgets::Label::Arguments`](#struct_ph_widgets_1_1_label_1_1_arguments) | 
`struct `[`PhWidgets::Basic::Arguments`](#struct_ph_widgets_1_1_basic_1_1_arguments) | 
`struct `[`PhWidgets::Numeric::Arguments`](#struct_ph_widgets_1_1_numeric_1_1_arguments) | 
`struct `[`PhWidgets::NumericFloat::Arguments`](#struct_ph_widgets_1_1_numeric_float_1_1_arguments) | 
`struct `[`PhWidgets::NumericInteger::Arguments`](#struct_ph_widgets_1_1_numeric_integer_1_1_arguments) | 
`struct `[`PhWidgets::Container::Arguments`](#struct_ph_widgets_1_1_container_1_1_arguments) | 
`struct `[`PhWidgets::Text::Arguments`](#struct_ph_widgets_1_1_text_1_1_arguments) | 
`struct `[`PhWidgets::OnOffButton::Arguments`](#struct_ph_widgets_1_1_on_off_button_1_1_arguments) | 
`struct `[`PhWidgets::Timer::Arguments`](#struct_ph_widgets_1_1_timer_1_1_arguments) | 
`struct `[`PhWidgets::Button::Arguments`](#struct_ph_widgets_1_1_button_1_1_arguments) | 
`struct `[`PhWidgets::ToggleButton::Arguments`](#struct_ph_widgets_1_1_toggle_button_1_1_arguments) | 
`struct `[`PhWidgets::Widget::ArgumentsEx`](#struct_ph_widgets_1_1_widget_1_1_arguments_ex) | 
`struct `[`PhWidgets::Widget::ArgUnsigned`](#struct_ph_widgets_1_1_widget_1_1_arg_unsigned) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgUnsigned`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_unsigned) | 
`struct `[`PhWidgets::Basic::ThisArgs::ArgUnsignedChar`](#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_unsigned_char) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgUnsignedChar`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_unsigned_char) | 
`struct `[`PhWidgets::Basic::ArgUnsignedChar`](#struct_ph_widgets_1_1_basic_1_1_arg_unsigned_char) | 
`struct `[`PhWidgets::Label::ArgUnsignedChar`](#struct_ph_widgets_1_1_label_1_1_arg_unsigned_char) | 
`struct `[`PhWidgets::Button::ThisArgs::ArgUnsignedChar`](#struct_ph_widgets_1_1_button_1_1_this_args_1_1_arg_unsigned_char) | 
`struct `[`PhWidgets::Button::ArgUnsignedChar`](#struct_ph_widgets_1_1_button_1_1_arg_unsigned_char) | 
`struct `[`PhWidgets::ToggleButton::ThisArgs::ArgUnsignedChar`](#struct_ph_widgets_1_1_toggle_button_1_1_this_args_1_1_arg_unsigned_char) | 
`struct `[`PhWidgets::ToggleButton::ArgUnsignedChar`](#struct_ph_widgets_1_1_toggle_button_1_1_arg_unsigned_char) | 
`struct `[`PhWidgets::Widget::ArgUnsignedLong`](#struct_ph_widgets_1_1_widget_1_1_arg_unsigned_long) | 
`struct `[`PhWidgets::Basic::ThisArgs::ArgUnsignedLong`](#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_unsigned_long) | 
`struct `[`PhWidgets::Basic::ArgUnsignedLong`](#struct_ph_widgets_1_1_basic_1_1_arg_unsigned_long) | 
`struct `[`PhWidgets::Timer::ThisArgs::ArgUnsignedLong`](#struct_ph_widgets_1_1_timer_1_1_this_args_1_1_arg_unsigned_long) | 
`struct `[`PhWidgets::Timer::ArgUnsignedLong`](#struct_ph_widgets_1_1_timer_1_1_arg_unsigned_long) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgUnsignedLong`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_unsigned_long) | 
`struct `[`PhWidgets::Widget::ArgUnsignedShort`](#struct_ph_widgets_1_1_widget_1_1_arg_unsigned_short) | 
`struct `[`PhWidgets::Label::ArgUnsignedShort`](#struct_ph_widgets_1_1_label_1_1_arg_unsigned_short) | 
`struct `[`PhWidgets::Basic::ThisArgs::ArgUnsignedShort`](#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_unsigned_short) | 
`struct `[`PhWidgets::Numeric::ThisArgs::ArgUnsignedShort`](#struct_ph_widgets_1_1_numeric_1_1_this_args_1_1_arg_unsigned_short) | 
`struct `[`PhWidgets::Numeric::ArgUnsignedShort`](#struct_ph_widgets_1_1_numeric_1_1_arg_unsigned_short) | 
`struct `[`PhWidgets::Basic::ArgUnsignedShort`](#struct_ph_widgets_1_1_basic_1_1_arg_unsigned_short) | 
`struct `[`PhWidgets::Widget::ThisArgs::ArgUnsignedShort`](#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_unsigned_short) | 
`struct `[`PhWidgets::Label::ThisArgs::ArgUnsignedShort`](#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_unsigned_short) | 
`struct `[`PhWidgets::Numeric::ThisArgs::ArgUnsignedShortFlag`](#struct_ph_widgets_1_1_numeric_1_1_this_args_1_1_arg_unsigned_short_flag) | 
`struct `[`PhWidgets::detail::def_help::Define::Array`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_array) | 
`struct `[`PhWidgets::detail::def_help::Define::Boolean`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_boolean) | 
`struct `[`PhWidgets::Widget::ThisCallbacks::Callback`](#struct_ph_widgets_1_1_widget_1_1_this_callbacks_1_1_callback) | 
`struct `[`PhWidgets::Widget::Callback`](#struct_ph_widgets_1_1_widget_1_1_callback) | 
`struct `[`PhWidgets::Basic::Callback`](#struct_ph_widgets_1_1_basic_1_1_callback) | 
`struct `[`PhWidgets::Container::ThisCallbacks::Callback`](#struct_ph_widgets_1_1_container_1_1_this_callbacks_1_1_callback) | 
`struct `[`PhWidgets::Basic::ThisCallbacks::Callback`](#struct_ph_widgets_1_1_basic_1_1_this_callbacks_1_1_callback) | 
`struct `[`PhWidgets::NumericFloat::ThisCallbacks::Callback`](#struct_ph_widgets_1_1_numeric_float_1_1_this_callbacks_1_1_callback) | 
`struct `[`PhWidgets::NumericFloat::Callback`](#struct_ph_widgets_1_1_numeric_float_1_1_callback) | 
`struct `[`PhWidgets::NumericInteger::ThisCallbacks::Callback`](#struct_ph_widgets_1_1_numeric_integer_1_1_this_callbacks_1_1_callback) | 
`struct `[`PhWidgets::NumericInteger::Callback`](#struct_ph_widgets_1_1_numeric_integer_1_1_callback) | 
`struct `[`PhWidgets::Container::Callback`](#struct_ph_widgets_1_1_container_1_1_callback) | 
`struct `[`PhWidgets::Text::ThisCallbacks::Callback`](#struct_ph_widgets_1_1_text_1_1_this_callbacks_1_1_callback) | 
`struct `[`PhWidgets::Text::Callback`](#struct_ph_widgets_1_1_text_1_1_callback) | 
`struct `[`PhWidgets::OnOffButton::ThisCallbacks::Callback`](#struct_ph_widgets_1_1_on_off_button_1_1_this_callbacks_1_1_callback) | 
`struct `[`PhWidgets::Timer::ThisCallbacks::Callback`](#struct_ph_widgets_1_1_timer_1_1_this_callbacks_1_1_callback) | 
`struct `[`PhWidgets::OnOffButton::Callback`](#struct_ph_widgets_1_1_on_off_button_1_1_callback) | 
`struct `[`PhWidgets::Timer::Callback`](#struct_ph_widgets_1_1_timer_1_1_callback) | 
`struct `[`PhWidgets::Widget::Callbacks`](#struct_ph_widgets_1_1_widget_1_1_callbacks) | 
`struct `[`PhWidgets::Basic::Callbacks`](#struct_ph_widgets_1_1_basic_1_1_callbacks) | 
`struct `[`PhWidgets::NumericFloat::Callbacks`](#struct_ph_widgets_1_1_numeric_float_1_1_callbacks) | 
`struct `[`PhWidgets::NumericInteger::Callbacks`](#struct_ph_widgets_1_1_numeric_integer_1_1_callbacks) | 
`struct `[`PhWidgets::Container::Callbacks`](#struct_ph_widgets_1_1_container_1_1_callbacks) | 
`struct `[`PhWidgets::Text::Callbacks`](#struct_ph_widgets_1_1_text_1_1_callbacks) | 
`struct `[`PhWidgets::OnOffButton::Callbacks`](#struct_ph_widgets_1_1_on_off_button_1_1_callbacks) | 
`struct `[`PhWidgets::Timer::Callbacks`](#struct_ph_widgets_1_1_timer_1_1_callbacks) | 
`struct `[`PhWidgets::detail::def_help::Define::Color`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_color) | 
`struct `[`PhWidgets::detail::def_help::Define::Complex`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_complex) | 
`struct `[`PhWidgets::ResourceFrom::Define`](#struct_ph_widgets_1_1_resource_from_1_1_define) | 
`struct `[`PhWidgets::detail::def_help::Define::Flag`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_flag) | 
`struct `[`PhWidgets::detail::def_help::Define::Function`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_function) | 
`struct `[`PhWidgets::Widget::ThisCallbacks::HotkeyCallback`](#struct_ph_widgets_1_1_widget_1_1_this_callbacks_1_1_hotkey_callback) | 
`struct `[`PhWidgets::Widget::HotkeyCallback`](#struct_ph_widgets_1_1_widget_1_1_hotkey_callback) | 
`struct `[`nullptr_t::identity`](#structnullptr__t_1_1identity) | 
`struct `[`PhWidgets::detail::def_help::Define::Image`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_image) | 
`struct `[`PhWidgets::detail::def_help::Define::Link`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_link) | 
`struct `[`PhWidgets::detail::def_help::Define::Pointer`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_pointer) | 
`struct `[`PhWidgets::Widget::ThisCallbacks::RawCallback`](#struct_ph_widgets_1_1_widget_1_1_this_callbacks_1_1_raw_callback) | 
`struct `[`PhWidgets::Widget::RawCallback`](#struct_ph_widgets_1_1_widget_1_1_raw_callback) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::struct_type, ResourceT >::remove_p`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_baff909f9802eaaccf3ce0ce6d0cd65d) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::struct_type, ResourceT >::remove_p< T * >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3affc664fd796ab51042d0445ef4c450) | 
`struct `[`PhWidgets::detail::def_help::Define::Scalar`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_scalar) | 
`struct `[`std::detail::SignUnsignChooser< false >::Signed`](#structstd_1_1detail_1_1_sign_unsign_chooser_3_01false_01_4_1_1_signed) | 
`struct `[`std::detail::SignUnsignChooser< true >::Signed`](#structstd_1_1detail_1_1_sign_unsign_chooser_3_01true_01_4_1_1_signed) | 
`struct `[`PhWidgets::detail::def_help::Define::String`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_string) | 
`struct `[`PhWidgets::detail::def_help::Define::Struct`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_struct) | 
`struct `[`PhWidgets::Label::ThisArgs`](#struct_ph_widgets_1_1_label_1_1_this_args) | 
`struct `[`PhWidgets::Button::ThisArgs`](#struct_ph_widgets_1_1_button_1_1_this_args) | 
`struct `[`PhWidgets::Timer::ThisArgs`](#struct_ph_widgets_1_1_timer_1_1_this_args) | 
`struct `[`PhWidgets::Widget::ThisArgs`](#struct_ph_widgets_1_1_widget_1_1_this_args) | 
`struct `[`PhWidgets::Basic::ThisArgs`](#struct_ph_widgets_1_1_basic_1_1_this_args) | 
`struct `[`PhWidgets::NumericInteger::ThisArgs`](#struct_ph_widgets_1_1_numeric_integer_1_1_this_args) | 
`struct `[`PhWidgets::NumericFloat::ThisArgs`](#struct_ph_widgets_1_1_numeric_float_1_1_this_args) | 
`struct `[`PhWidgets::OnOffButton::ThisArgs`](#struct_ph_widgets_1_1_on_off_button_1_1_this_args) | 
`struct `[`PhWidgets::Container::ThisArgs`](#struct_ph_widgets_1_1_container_1_1_this_args) | 
`struct `[`PhWidgets::Text::ThisArgs`](#struct_ph_widgets_1_1_text_1_1_this_args) | 
`struct `[`PhWidgets::ToggleButton::ThisArgs`](#struct_ph_widgets_1_1_toggle_button_1_1_this_args) | 
`struct `[`PhWidgets::Numeric::ThisArgs`](#struct_ph_widgets_1_1_numeric_1_1_this_args) | 
`struct `[`PhWidgets::Basic::ThisCallbacks`](#struct_ph_widgets_1_1_basic_1_1_this_callbacks) | 
`struct `[`PhWidgets::NumericFloat::ThisCallbacks`](#struct_ph_widgets_1_1_numeric_float_1_1_this_callbacks) | 
`struct `[`PhWidgets::Timer::ThisCallbacks`](#struct_ph_widgets_1_1_timer_1_1_this_callbacks) | 
`struct `[`PhWidgets::Text::ThisCallbacks`](#struct_ph_widgets_1_1_text_1_1_this_callbacks) | 
`struct `[`PhWidgets::OnOffButton::ThisCallbacks`](#struct_ph_widgets_1_1_on_off_button_1_1_this_callbacks) | 
`struct `[`PhWidgets::Widget::ThisCallbacks`](#struct_ph_widgets_1_1_widget_1_1_this_callbacks) | 
`struct `[`PhWidgets::Container::ThisCallbacks`](#struct_ph_widgets_1_1_container_1_1_this_callbacks) | 
`struct `[`PhWidgets::NumericInteger::ThisCallbacks`](#struct_ph_widgets_1_1_numeric_integer_1_1_this_callbacks) | 
`struct `[`std::detail::SignUnsignChooser< false >::Unsigned`](#structstd_1_1detail_1_1_sign_unsign_chooser_3_01false_01_4_1_1_unsigned) | 
`struct `[`std::detail::SignUnsignChooser< true >::Unsigned`](#structstd_1_1detail_1_1_sign_unsign_chooser_3_01true_01_4_1_1_unsigned) | 
`struct `[`PhWidgets::WidgetResourceGroupType::WidgetArgumentGroupType`](#struct_ph_widgets_1_1_widget_resource_group_type_1_1_widget_argument_group_type) | 
`struct `[`PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksT, ArgT, ResourceGroupT, ResourceT >::WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197) | 
`struct `[`PhWidgets::detail::def_orig::ArgumentType::WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments) | 
`struct `[`PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsT, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >::WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c) | 
`struct `[`PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >::WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f) | 
`struct `[`PhWidgets::WidgetResourceGroupType::WidgetCallbackGroupType`](#struct_ph_widgets_1_1_widget_resource_group_type_1_1_widget_callback_group_type) | 
`struct `[`PhWidgets::detail::def_orig::LinkType< WidgetArgumentsT, WidgetCallbacksBase, LinkT, ResourceGroupT >::WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145) | 
`struct `[`PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksBase, LinkT, ResourceGroupT >::WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23) | 
`struct `[`PhWidgets::detail::def_orig::LinkType::WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks) | 
`struct `[`PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksT, LinkT, ResourceGroupT >::WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e) | 

## Members

#### `define `[`AbGetABW`](#_ph_widgets_func_8h_1a27b25f95db1921b68b93fa4d2e2390de) {#_ph_widgets_func_8h_1a27b25f95db1921b68b93fa4d2e2390de}

#### `define `[`AbGetABWS`](#_ph_widgets_func_8h_1a2a8da46795f3240639ce7a3f094fb1d7) {#_ph_widgets_func_8h_1a2a8da46795f3240639ce7a3f094fb1d7}

#### `define `[`forever`](#code__extensions_8h_1a8c25998f80abf59bbbc3fd3011d8bba6) {#code__extensions_8h_1a8c25998f80abf59bbbc3fd3011d8bba6}

#### `define `[`__has_feature`](#code__extensions_8h_1af989845e24678c452b9222afdac95e7f) {#code__extensions_8h_1af989845e24678c452b9222afdac95e7f}

#### `define `[`nullptr`](#code__extensions_8h_1ab979d9d4b4923f7c54d6caa6e1a61936) {#code__extensions_8h_1ab979d9d4b4923f7c54d6caa6e1a61936}

#### `define `[`CONCATENATE`](#code__extensions_8h_1a5617b2cffb7277a1386c6d22cc0ed458) {#code__extensions_8h_1a5617b2cffb7277a1386c6d22cc0ed458}

#### `define `[`CONCATENATE1`](#code__extensions_8h_1a720b19e8da7888c44f8967645746461a) {#code__extensions_8h_1a720b19e8da7888c44f8967645746461a}

#### `define `[`CONCATENATE2`](#code__extensions_8h_1a51db04648044828a15b0ed085158e3e5) {#code__extensions_8h_1a51db04648044828a15b0ed085158e3e5}

#### `define `[`STATIC_ASSERT`](#code__extensions_8h_1a4fb984a6b42d864a6ad0f60cfcdf3c3a) {#code__extensions_8h_1a4fb984a6b42d864a6ad0f60cfcdf3c3a}

#### `define `[`static_assert`](#code__extensions_8h_1a92da053d05db23c922b5f4184f22bff3) {#code__extensions_8h_1a92da053d05db23c922b5f4184f22bff3}

#### `define `[`countof`](#code__extensions_8h_1ad95c8ecaa04eb417c1ddd2e7cee88053) {#code__extensions_8h_1ad95c8ecaa04eb417c1ddd2e7cee88053}

#### `public std::map< PtWidget_t *, int > & `[`ABW`](#_widget_8cpp_1a49f2063170e6dac68e7b7499bbaf903f)`()` {#_widget_8cpp_1a49f2063170e6dac68e7b7499bbaf903f}

#### `public std::vector< std::set< PtWidget_t * > > & `[`ABN`](#_widget_8cpp_1aad4fdb0b38be1bab9467010c9d71f60a)`()` {#_widget_8cpp_1aad4fdb0b38be1bab9467010c9d71f60a}

#### `public std::set< PtWidget_t * > & `[`ValidWidgets`](#_widget_8cpp_1abcbcaae912e2cf8434d833241d89eb6a)`()` {#_widget_8cpp_1abcbcaae912e2cf8434d833241d89eb6a}

#### `public int `[`RemoveValidWidget`](#_widget_8cpp_1a4fe4e18f1568e0071ccb51eb25c945ef)`(PtWidget_t * wdg,void *,PtCallbackInfo_t *)` {#_widget_8cpp_1a4fe4e18f1568e0071ccb51eb25c945ef}

#### `public void `[`AddDestroyedLink`](#_widget_8cpp_1af1660691ee50c295f9817f3fc9a5a9cc)`(PtWidget_t * wdg,int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback)` {#_widget_8cpp_1af1660691ee50c295f9817f3fc9a5a9cc}

# namespace `cppproperties` {#namespacecppproperties}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`cppproperties::property`](#classcppproperties_1_1property) | 
`class `[`cppproperties::property< ValueT, detail::property_flag::ro >`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4) | 
`class `[`cppproperties::property< ValueT, detail::property_flag::rw >`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4) | 
`class `[`cppproperties::property< ValueT, detail::property_flag::wo >`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4) | 
`class `[`cppproperties::property< void, detail::property_flag::ro >`](#classcppproperties_1_1property_3_01void_00_01detail_1_1property__flag_1_1ro_01_4) | 
`class `[`cppproperties::property< void, detail::property_flag::rw >`](#classcppproperties_1_1property_3_01void_00_01detail_1_1property__flag_1_1rw_01_4) | 
`class `[`cppproperties::property< void, detail::property_flag::wo >`](#classcppproperties_1_1property_3_01void_00_01detail_1_1property__flag_1_1wo_01_4) | 

# class `cppproperties::property` {#classcppproperties_1_1property}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `cppproperties::property< ValueT, detail::property_flag::ro >` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1a0d34811b736a17453ffad992d71dcf46)`(value_t const & value)` | 
`public inline const value_t & `[`get`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1aba2f6ab64cc113000c1d4a2a7a1535a5)`() const` | 
`public inline  `[`operator const value_t &`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1a714fb9c8ceab03f82e2f37846e5e3049)`() const` | 
`public inline const value_t & `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1adc0b20e5f24902d06e45d8dd5f1b2bc7)`(void) const` | 

## Members

#### `public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1a0d34811b736a17453ffad992d71dcf46)`(value_t const & value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1a0d34811b736a17453ffad992d71dcf46}

#### `public inline const value_t & `[`get`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1aba2f6ab64cc113000c1d4a2a7a1535a5)`() const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1aba2f6ab64cc113000c1d4a2a7a1535a5}

#### `public inline  `[`operator const value_t &`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1a714fb9c8ceab03f82e2f37846e5e3049)`() const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1a714fb9c8ceab03f82e2f37846e5e3049}

#### `public inline const value_t & `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1adc0b20e5f24902d06e45d8dd5f1b2bc7)`(void) const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1adc0b20e5f24902d06e45d8dd5f1b2bc7}

# class `cppproperties::property< ValueT, detail::property_flag::rw >` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a4fd4fe0920697901a52c435a70a1fb9a)`()` | 
`public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a306f24b64f2375fd96e48b4e08c05d28)`(ValueT value)` | 
`public inline void `[`set`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a7b9ea0c3a346f9e59425c417332819ed)`(value_t const & value)` | 
`public inline value_t & `[`get`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a7584f513e4f53b17b841d21bdc20b4c3)`() const` | 
`public inline `[`property`](#classcppproperties_1_1property)` & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1ad8a3f8158dc0e47d218af25ef9411868)`(value_t const & value)` | 
`public inline  `[`operator value_t &`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a22a0de71dfe8321aec017306553f307e)`() const` | 
`public inline value_t `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a857c76b11e10e21db42c53c5dc9bdabc)`(void) const` | 
`public inline void `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a3ffd4487a61fe84d1147b0b2ee3a83b4)`(value_t const & value)` | 

## Members

#### `public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a4fd4fe0920697901a52c435a70a1fb9a)`()` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a4fd4fe0920697901a52c435a70a1fb9a}

#### `public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a306f24b64f2375fd96e48b4e08c05d28)`(ValueT value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a306f24b64f2375fd96e48b4e08c05d28}

#### `public inline void `[`set`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a7b9ea0c3a346f9e59425c417332819ed)`(value_t const & value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a7b9ea0c3a346f9e59425c417332819ed}

#### `public inline value_t & `[`get`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a7584f513e4f53b17b841d21bdc20b4c3)`() const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a7584f513e4f53b17b841d21bdc20b4c3}

#### `public inline `[`property`](#classcppproperties_1_1property)` & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1ad8a3f8158dc0e47d218af25ef9411868)`(value_t const & value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1ad8a3f8158dc0e47d218af25ef9411868}

#### `public inline  `[`operator value_t &`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a22a0de71dfe8321aec017306553f307e)`() const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a22a0de71dfe8321aec017306553f307e}

#### `public inline value_t `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a857c76b11e10e21db42c53c5dc9bdabc)`(void) const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a857c76b11e10e21db42c53c5dc9bdabc}

#### `public inline void `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a3ffd4487a61fe84d1147b0b2ee3a83b4)`(value_t const & value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1a3ffd4487a61fe84d1147b0b2ee3a83b4}

# class `cppproperties::property< ValueT, detail::property_flag::wo >` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a53bbd71b9e62ef7bb82c143010ee5ad0)`()` | 
`public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a4d4913e4dbf9ca980f2bb6baf32c2b3e)`(ValueT value)` | 
`public inline void `[`set`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a12a99b17fb8fb64acf9b6384ec8ac97a)`(value_t const & value)` | 
`public inline `[`property`](#classcppproperties_1_1property)` & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1ae0967864f4175a5affa27d8d67590101)`(value_t const & value)` | 
`public inline void `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a5febc58cc4912517bee852b31e36c148)`(value_t const & value)` | 

## Members

#### `public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a53bbd71b9e62ef7bb82c143010ee5ad0)`()` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a53bbd71b9e62ef7bb82c143010ee5ad0}

#### `public inline  `[`property`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a4d4913e4dbf9ca980f2bb6baf32c2b3e)`(ValueT value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a4d4913e4dbf9ca980f2bb6baf32c2b3e}

#### `public inline void `[`set`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a12a99b17fb8fb64acf9b6384ec8ac97a)`(value_t const & value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a12a99b17fb8fb64acf9b6384ec8ac97a}

#### `public inline `[`property`](#classcppproperties_1_1property)` & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1ae0967864f4175a5affa27d8d67590101)`(value_t const & value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1ae0967864f4175a5affa27d8d67590101}

#### `public inline void `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a5febc58cc4912517bee852b31e36c148)`(value_t const & value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1a5febc58cc4912517bee852b31e36c148}

# class `cppproperties::property< void, detail::property_flag::ro >` {#classcppproperties_1_1property_3_01void_00_01detail_1_1property__flag_1_1ro_01_4}

```
class cppproperties::property< void, detail::property_flag::ro >
  : public cppproperties::detail::property_flag
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `cppproperties::property< void, detail::property_flag::rw >` {#classcppproperties_1_1property_3_01void_00_01detail_1_1property__flag_1_1rw_01_4}

```
class cppproperties::property< void, detail::property_flag::rw >
  : public cppproperties::detail::property_flag
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `cppproperties::property< void, detail::property_flag::wo >` {#classcppproperties_1_1property_3_01void_00_01detail_1_1property__flag_1_1wo_01_4}

```
class cppproperties::property< void, detail::property_flag::wo >
  : public cppproperties::detail::property_flag
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `cppproperties::detail` {#namespacecppproperties_1_1detail}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`cppproperties::detail::flag_chooser`](#structcppproperties_1_1detail_1_1flag__chooser) | 
`struct `[`cppproperties::detail::flag_chooser< T1 & >`](#structcppproperties_1_1detail_1_1flag__chooser_3_01_t1_01_6_01_4) | 
`struct `[`cppproperties::detail::flag_chooser_helper`](#structcppproperties_1_1detail_1_1flag__chooser__helper) | 
`struct `[`cppproperties::detail::flag_chooser_helper< ValueT, ValueT >`](#structcppproperties_1_1detail_1_1flag__chooser__helper_3_01_value_t_00_01_value_t_01_4) | 
`struct `[`cppproperties::detail::flag_chooser_helper< ValueT, void >`](#structcppproperties_1_1detail_1_1flag__chooser__helper_3_01_value_t_00_01void_01_4) | 
`struct `[`cppproperties::detail::flag_chooser_helper< void, void >`](#structcppproperties_1_1detail_1_1flag__chooser__helper_3_01void_00_01void_01_4) | 
`struct `[`cppproperties::detail::get_parent_func`](#structcppproperties_1_1detail_1_1get__parent__func) | 
`struct `[`cppproperties::detail::get_parent_func< ValueT, void >`](#structcppproperties_1_1detail_1_1get__parent__func_3_01_value_t_00_01void_01_4) | 
`struct `[`cppproperties::detail::get_parent_func< void, ParentT >`](#structcppproperties_1_1detail_1_1get__parent__func_3_01void_00_01_parent_t_01_4) | 
`struct `[`cppproperties::detail::get_parent_func< void, void >`](#structcppproperties_1_1detail_1_1get__parent__func_3_01void_00_01void_01_4) | 
`struct `[`cppproperties::detail::property_flag`](#structcppproperties_1_1detail_1_1property__flag) | 
`struct `[`cppproperties::detail::remove_const`](#structcppproperties_1_1detail_1_1remove__const) | 
`struct `[`cppproperties::detail::remove_const< const T >`](#structcppproperties_1_1detail_1_1remove__const_3_01const_01_t_01_4) | 
`struct `[`cppproperties::detail::remove_reference`](#structcppproperties_1_1detail_1_1remove__reference) | 
`struct `[`cppproperties::detail::remove_reference< T & >`](#structcppproperties_1_1detail_1_1remove__reference_3_01_t_01_6_01_4) | 
`struct `[`cppproperties::detail::Void`](#structcppproperties_1_1detail_1_1_void) | 

# struct `cppproperties::detail::flag_chooser` {#structcppproperties_1_1detail_1_1flag__chooser}

```
struct cppproperties::detail::flag_chooser
  : public cppproperties::detail::flag_chooser_helper< T1, const T1 >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::flag_chooser< T1 & >` {#structcppproperties_1_1detail_1_1flag__chooser_3_01_t1_01_6_01_4}

```
struct cppproperties::detail::flag_chooser< T1 & >
  : public cppproperties::detail::flag_chooser_helper< T1, const T1 >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::flag_chooser_helper` {#structcppproperties_1_1detail_1_1flag__chooser__helper}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::flag_chooser_helper< ValueT, ValueT >` {#structcppproperties_1_1detail_1_1flag__chooser__helper_3_01_value_t_00_01_value_t_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::flag_chooser_helper< ValueT, void >` {#structcppproperties_1_1detail_1_1flag__chooser__helper_3_01_value_t_00_01void_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::flag_chooser_helper< void, void >` {#structcppproperties_1_1detail_1_1flag__chooser__helper_3_01void_00_01void_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::get_parent_func` {#structcppproperties_1_1detail_1_1get__parent__func}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::get_parent_func< ValueT, void >` {#structcppproperties_1_1detail_1_1get__parent__func_3_01_value_t_00_01void_01_4}

```
struct cppproperties::detail::get_parent_func< ValueT, void >
  : public cppproperties::detail::get_parent_func< void, void >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::get_parent_func< void, ParentT >` {#structcppproperties_1_1detail_1_1get__parent__func_3_01void_00_01_parent_t_01_4}

```
struct cppproperties::detail::get_parent_func< void, ParentT >
  : public cppproperties::detail::get_parent_func< void, void >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::get_parent_func< void, void >` {#structcppproperties_1_1detail_1_1get__parent__func_3_01void_00_01void_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::property_flag` {#structcppproperties_1_1detail_1_1property__flag}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::remove_const` {#structcppproperties_1_1detail_1_1remove__const}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::remove_const< const T >` {#structcppproperties_1_1detail_1_1remove__const_3_01const_01_t_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::remove_reference` {#structcppproperties_1_1detail_1_1remove__reference}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::remove_reference< T & >` {#structcppproperties_1_1detail_1_1remove__reference_3_01_t_01_6_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `cppproperties::detail::Void` {#structcppproperties_1_1detail_1_1_void}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `detail` {#namespacedetail}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`detail::StaticAssertion`](#structdetail_1_1_static_assertion) | 
`struct `[`detail::StaticAssertion< true >`](#structdetail_1_1_static_assertion_3_01true_01_4) | 
`struct `[`detail::StaticAssertionTest`](#structdetail_1_1_static_assertion_test) | 

# struct `detail::StaticAssertion` {#structdetail_1_1_static_assertion}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `detail::StaticAssertion< true >` {#structdetail_1_1_static_assertion_3_01true_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `detail::StaticAssertionTest` {#structdetail_1_1_static_assertion_test}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `phevents` {#namespacephevents}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`phevents::phevent`](#classphevents_1_1phevent) | 

# class `phevents::phevent` {#classphevents_1_1phevent}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `phevents::detail` {#namespacephevents_1_1detail}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`phevents::detail::get_parent_func`](#structphevents_1_1detail_1_1get__parent__func) | 
`struct `[`phevents::detail::get_parent_func< ValueT, void >`](#structphevents_1_1detail_1_1get__parent__func_3_01_value_t_00_01void_01_4) | 
`struct `[`phevents::detail::get_parent_func< void, ParentT >`](#structphevents_1_1detail_1_1get__parent__func_3_01void_00_01_parent_t_01_4) | 
`struct `[`phevents::detail::get_parent_func< void, void >`](#structphevents_1_1detail_1_1get__parent__func_3_01void_00_01void_01_4) | 
`struct `[`phevents::detail::Void`](#structphevents_1_1detail_1_1_void) | 

# struct `phevents::detail::get_parent_func` {#structphevents_1_1detail_1_1get__parent__func}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `phevents::detail::get_parent_func< ValueT, void >` {#structphevents_1_1detail_1_1get__parent__func_3_01_value_t_00_01void_01_4}

```
struct phevents::detail::get_parent_func< ValueT, void >
  : public phevents::detail::get_parent_func< void, void >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `phevents::detail::get_parent_func< void, ParentT >` {#structphevents_1_1detail_1_1get__parent__func_3_01void_00_01_parent_t_01_4}

```
struct phevents::detail::get_parent_func< void, ParentT >
  : public phevents::detail::get_parent_func< void, void >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `phevents::detail::get_parent_func< void, void >` {#structphevents_1_1detail_1_1get__parent__func_3_01void_00_01void_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `phevents::detail::Void` {#structphevents_1_1detail_1_1_void}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `PhWidgets` {#namespace_ph_widgets}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public PtWidget_t * `[`GetABW`](#_ph_widgets_func_8h_1a7c7b64cb0e684958670f3167c2db1303)`(int n)`            | 
`public std::vector< PtWidget_t * > `[`GetABW`](#_ph_widgets_func_8h_1ac206c232c8826571f53382863b0625dd)`()`            | 
`public size_t `[`GetABWCount`](#_ph_widgets_func_8h_1a2159c4bd6f0db42394d14a69d532ede8)`()`            | 
`class `[`PhWidgets::Basic`](#class_ph_widgets_1_1_basic) | 
`class `[`PhWidgets::Button`](#class_ph_widgets_1_1_button) | 
`class `[`PhWidgets::Compound`](#class_ph_widgets_1_1_compound) | 
`class `[`PhWidgets::Container`](#class_ph_widgets_1_1_container) | 
`class `[`PhWidgets::Label`](#class_ph_widgets_1_1_label) | 
`class `[`PhWidgets::Numeric`](#class_ph_widgets_1_1_numeric) | 
`class `[`PhWidgets::NumericFloat`](#class_ph_widgets_1_1_numeric_float) | 
`class `[`PhWidgets::NumericInteger`](#class_ph_widgets_1_1_numeric_integer) | 
`class `[`PhWidgets::OnOffButton`](#class_ph_widgets_1_1_on_off_button) | 
`class `[`PhWidgets::Text`](#class_ph_widgets_1_1_text) | 
`class `[`PhWidgets::Timer`](#class_ph_widgets_1_1_timer) | 
`class `[`PhWidgets::ToggleButton`](#class_ph_widgets_1_1_toggle_button) | 
`class `[`PhWidgets::Widget`](#class_ph_widgets_1_1_widget) | 
`struct `[`PhWidgets::Events`](#struct_ph_widgets_1_1_events) | 
`struct `[`PhWidgets::Hotkeys`](#struct_ph_widgets_1_1_hotkeys) | 
`struct `[`PhWidgets::KeyModes`](#struct_ph_widgets_1_1_key_modes) | 
`struct `[`PhWidgets::ResourceFrom`](#struct_ph_widgets_1_1_resource_from) | 
`struct `[`PhWidgets::WidgetResourceGroupType`](#struct_ph_widgets_1_1_widget_resource_group_type) | 

## Members

#### `public PtWidget_t * `[`GetABW`](#_ph_widgets_func_8h_1a7c7b64cb0e684958670f3167c2db1303)`(int n)` {#_ph_widgets_func_8h_1a7c7b64cb0e684958670f3167c2db1303}

#### `public std::vector< PtWidget_t * > `[`GetABW`](#_ph_widgets_func_8h_1ac206c232c8826571f53382863b0625dd)`()` {#_ph_widgets_func_8h_1ac206c232c8826571f53382863b0625dd}

#### `public size_t `[`GetABWCount`](#_ph_widgets_func_8h_1a2159c4bd6f0db42394d14a69d532ede8)`()` {#_ph_widgets_func_8h_1a2159c4bd6f0db42394d14a69d532ede8}

# class `PhWidgets::Basic` {#class_ph_widgets_1_1_basic}

```
class PhWidgets::Basic
  : public PhWidgets::Widget
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_basic_1a342ed72611f6342e1cefd05deeebfcee) | 
`public `[`property](#classcppproperties_1_1property)< PgColor_t >::bind< [Basic`](#class_ph_widgets_1_1_basic)`, &Basic::getColor, &Basic::setColor > `[`Color`](#class_ph_widgets_1_1_basic_1ae685f5d6b9e1cc163d6b614158667fc4) | 
`public `[`property](#classcppproperties_1_1property)< PgColor_t >::bind< [Basic`](#class_ph_widgets_1_1_basic)`, &Basic::getFillColor, &Basic::setFillColor > `[`FillColor`](#class_ph_widgets_1_1_basic_1a19a607e9a511a8ba35cfd80cda1228d3) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::activate > `[`Activate`](#class_ph_widgets_1_1_basic_1a65f954e2ff0a85db86c4b3c3cae5da84) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::arm > `[`Arm`](#class_ph_widgets_1_1_basic_1a6c7f755b2bd49020097534e2f6086a56) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::disarm > `[`Disarm`](#class_ph_widgets_1_1_basic_1a96f2230a0d5d4ed0690132ae9b95fed4) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::got_focus > `[`GotFocus`](#class_ph_widgets_1_1_basic_1a5594d207858b2c6e8359378265ee2979) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::lost_focus > `[`LostFocus`](#class_ph_widgets_1_1_basic_1ab9f0b70e979bded9059a3537c8720a45) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::menu > `[`Menu`](#class_ph_widgets_1_1_basic_1a5bbdea02779187578568b058de460302) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::repeat > `[`Repeat`](#class_ph_widgets_1_1_basic_1a6a66cbc8b3d4aba78822e66da21be0be) | 
`public  `[`Basic`](#class_ph_widgets_1_1_basic_1a3439f970ba69cd15f0676991b65a939b)`(int abn)` | 
`public  `[`Basic`](#class_ph_widgets_1_1_basic_1a0bfc1e94b748ad4a035c95d9752dc120)`(PtWidget_t * wdg)` | 
`public  `[`Basic`](#class_ph_widgets_1_1_basic_1a02d4448e75932912dc8a45d2d4b72ee5)`(const `[`Basic`](#class_ph_widgets_1_1_basic)` & rhs)` | 
`public `[`Basic`](#class_ph_widgets_1_1_basic)` & `[`operator=`](#class_ph_widgets_1_1_basic_1aa7fa437e558cc26749916047620df4de)`(const `[`Basic`](#class_ph_widgets_1_1_basic)` & rhs)` | 
`public void `[`OnActivated`](#class_ph_widgets_1_1_basic_1ace9b1e664b837b0b73500cd11be2fbe3)`(PtCallbackInfo_t * info)` | 
`public void `[`OnArmed`](#class_ph_widgets_1_1_basic_1acfbe095bfafe359ee7857da6a6482ac4)`(PtCallbackInfo_t * info)` | 
`public void `[`OnDisarmed`](#class_ph_widgets_1_1_basic_1a3cbc6010ff29640cf30ebd42e63563e9)`(PtCallbackInfo_t * info)` | 
`public void `[`OnGotFocused`](#class_ph_widgets_1_1_basic_1ac145c725bf99e1b8911584120d770501)`(PtCallbackInfo_t * info)` | 
`public void `[`OnLostFocus`](#class_ph_widgets_1_1_basic_1ab6087b02619836fc60791b2e39444f5e)`(PtCallbackInfo_t * info)` | 
`public void `[`OnMenu`](#class_ph_widgets_1_1_basic_1ab6be5aaabbd44da7e11ccbeba740deda)`(PtCallbackInfo_t * info)` | 
`public void `[`OnRepeat`](#class_ph_widgets_1_1_basic_1a28eb314eef33b094804dd63c7a969a21)`(PtCallbackInfo_t * info)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_basic_1a12f67929a8654da6184e6cf8a095e8b1)`()` | 
`protected void `[`setColor`](#class_ph_widgets_1_1_basic_1a2c5c1573405db9192a98a6923f1a097b)`(PgColor_t)` | 
`protected PgColor_t `[`getColor`](#class_ph_widgets_1_1_basic_1a521aa1d94004642d105fe53d50e19ba4)`() const` | 
`protected void `[`setFillColor`](#class_ph_widgets_1_1_basic_1ad5f846094068a6c52e787b30b0749326)`(PgColor_t)` | 
`protected PgColor_t `[`getFillColor`](#class_ph_widgets_1_1_basic_1a3f9bf2928dfeae2a9b25daf23e5e8d25)`() const` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_basic_1a342ed72611f6342e1cefd05deeebfcee) {#class_ph_widgets_1_1_basic_1a342ed72611f6342e1cefd05deeebfcee}

#### `public `[`property](#classcppproperties_1_1property)< PgColor_t >::bind< [Basic`](#class_ph_widgets_1_1_basic)`, &Basic::getColor, &Basic::setColor > `[`Color`](#class_ph_widgets_1_1_basic_1ae685f5d6b9e1cc163d6b614158667fc4) {#class_ph_widgets_1_1_basic_1ae685f5d6b9e1cc163d6b614158667fc4}

#### `public `[`property](#classcppproperties_1_1property)< PgColor_t >::bind< [Basic`](#class_ph_widgets_1_1_basic)`, &Basic::getFillColor, &Basic::setFillColor > `[`FillColor`](#class_ph_widgets_1_1_basic_1a19a607e9a511a8ba35cfd80cda1228d3) {#class_ph_widgets_1_1_basic_1a19a607e9a511a8ba35cfd80cda1228d3}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::activate > `[`Activate`](#class_ph_widgets_1_1_basic_1a65f954e2ff0a85db86c4b3c3cae5da84) {#class_ph_widgets_1_1_basic_1a65f954e2ff0a85db86c4b3c3cae5da84}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::arm > `[`Arm`](#class_ph_widgets_1_1_basic_1a6c7f755b2bd49020097534e2f6086a56) {#class_ph_widgets_1_1_basic_1a6c7f755b2bd49020097534e2f6086a56}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::disarm > `[`Disarm`](#class_ph_widgets_1_1_basic_1a96f2230a0d5d4ed0690132ae9b95fed4) {#class_ph_widgets_1_1_basic_1a96f2230a0d5d4ed0690132ae9b95fed4}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::got_focus > `[`GotFocus`](#class_ph_widgets_1_1_basic_1a5594d207858b2c6e8359378265ee2979) {#class_ph_widgets_1_1_basic_1a5594d207858b2c6e8359378265ee2979}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::lost_focus > `[`LostFocus`](#class_ph_widgets_1_1_basic_1ab9f0b70e979bded9059a3537c8720a45) {#class_ph_widgets_1_1_basic_1ab9f0b70e979bded9059a3537c8720a45}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::menu > `[`Menu`](#class_ph_widgets_1_1_basic_1a5bbdea02779187578568b058de460302) {#class_ph_widgets_1_1_basic_1a5bbdea02779187578568b058de460302}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Basic`](#class_ph_widgets_1_1_basic)`, Basic::Callbacks::repeat > `[`Repeat`](#class_ph_widgets_1_1_basic_1a6a66cbc8b3d4aba78822e66da21be0be) {#class_ph_widgets_1_1_basic_1a6a66cbc8b3d4aba78822e66da21be0be}

#### `public  `[`Basic`](#class_ph_widgets_1_1_basic_1a3439f970ba69cd15f0676991b65a939b)`(int abn)` {#class_ph_widgets_1_1_basic_1a3439f970ba69cd15f0676991b65a939b}

#### `public  `[`Basic`](#class_ph_widgets_1_1_basic_1a0bfc1e94b748ad4a035c95d9752dc120)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_basic_1a0bfc1e94b748ad4a035c95d9752dc120}

#### `public  `[`Basic`](#class_ph_widgets_1_1_basic_1a02d4448e75932912dc8a45d2d4b72ee5)`(const `[`Basic`](#class_ph_widgets_1_1_basic)` & rhs)` {#class_ph_widgets_1_1_basic_1a02d4448e75932912dc8a45d2d4b72ee5}

#### `public `[`Basic`](#class_ph_widgets_1_1_basic)` & `[`operator=`](#class_ph_widgets_1_1_basic_1aa7fa437e558cc26749916047620df4de)`(const `[`Basic`](#class_ph_widgets_1_1_basic)` & rhs)` {#class_ph_widgets_1_1_basic_1aa7fa437e558cc26749916047620df4de}

#### `public void `[`OnActivated`](#class_ph_widgets_1_1_basic_1ace9b1e664b837b0b73500cd11be2fbe3)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_basic_1ace9b1e664b837b0b73500cd11be2fbe3}

#### `public void `[`OnArmed`](#class_ph_widgets_1_1_basic_1acfbe095bfafe359ee7857da6a6482ac4)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_basic_1acfbe095bfafe359ee7857da6a6482ac4}

#### `public void `[`OnDisarmed`](#class_ph_widgets_1_1_basic_1a3cbc6010ff29640cf30ebd42e63563e9)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_basic_1a3cbc6010ff29640cf30ebd42e63563e9}

#### `public void `[`OnGotFocused`](#class_ph_widgets_1_1_basic_1ac145c725bf99e1b8911584120d770501)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_basic_1ac145c725bf99e1b8911584120d770501}

#### `public void `[`OnLostFocus`](#class_ph_widgets_1_1_basic_1ab6087b02619836fc60791b2e39444f5e)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_basic_1ab6087b02619836fc60791b2e39444f5e}

#### `public void `[`OnMenu`](#class_ph_widgets_1_1_basic_1ab6be5aaabbd44da7e11ccbeba740deda)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_basic_1ab6be5aaabbd44da7e11ccbeba740deda}

#### `public void `[`OnRepeat`](#class_ph_widgets_1_1_basic_1a28eb314eef33b094804dd63c7a969a21)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_basic_1a28eb314eef33b094804dd63c7a969a21}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_basic_1a12f67929a8654da6184e6cf8a095e8b1)`()` {#class_ph_widgets_1_1_basic_1a12f67929a8654da6184e6cf8a095e8b1}

#### `protected void `[`setColor`](#class_ph_widgets_1_1_basic_1a2c5c1573405db9192a98a6923f1a097b)`(PgColor_t)` {#class_ph_widgets_1_1_basic_1a2c5c1573405db9192a98a6923f1a097b}

#### `protected PgColor_t `[`getColor`](#class_ph_widgets_1_1_basic_1a521aa1d94004642d105fe53d50e19ba4)`() const` {#class_ph_widgets_1_1_basic_1a521aa1d94004642d105fe53d50e19ba4}

#### `protected void `[`setFillColor`](#class_ph_widgets_1_1_basic_1ad5f846094068a6c52e787b30b0749326)`(PgColor_t)` {#class_ph_widgets_1_1_basic_1ad5f846094068a6c52e787b30b0749326}

#### `protected PgColor_t `[`getFillColor`](#class_ph_widgets_1_1_basic_1a3f9bf2928dfeae2a9b25daf23e5e8d25)`() const` {#class_ph_widgets_1_1_basic_1a3f9bf2928dfeae2a9b25daf23e5e8d25}

# class `PhWidgets::Button` {#class_ph_widgets_1_1_button}

```
class PhWidgets::Button
  : public PhWidgets::Label
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_button_1a686e7441decb676aaeaec6bca9c21795) | 
`public `[`property](#classcppproperties_1_1property)< PgColor_t >::bind< [Button`](#class_ph_widgets_1_1_button)`, &Button::getArmColor, &Button::setArmColor > `[`ArmColor`](#class_ph_widgets_1_1_button_1a18ad594f866e00f99a98d45977865051) | 
`public  `[`Button`](#class_ph_widgets_1_1_button_1a395e571f578ef70b0fa482aa6f3de69c)`(int abn)` | 
`public  `[`Button`](#class_ph_widgets_1_1_button_1aa3e73bf53aec5dc27fbb58c818996abd)`(PtWidget_t * wdg)` | 
`public  `[`Button`](#class_ph_widgets_1_1_button_1abb2d2808750b494cc17677246c831147)`(const `[`Button`](#class_ph_widgets_1_1_button)` & rhs)` | 
`public `[`Button`](#class_ph_widgets_1_1_button)` & `[`operator=`](#class_ph_widgets_1_1_button_1a6d54cee3aecd026db3541686774a053b)`(const `[`Button`](#class_ph_widgets_1_1_button)` & rhs)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_button_1a4bd4f650e382a7a5501a12dfb7a6b714)`()` | 
`protected void `[`setArmColor`](#class_ph_widgets_1_1_button_1aabb7c22336f7dba1637cf6752027c617)`(PgColor_t)` | 
`protected PgColor_t `[`getArmColor`](#class_ph_widgets_1_1_button_1ad1a569cd4931ab5602b568510e59112f)`() const` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_button_1a686e7441decb676aaeaec6bca9c21795) {#class_ph_widgets_1_1_button_1a686e7441decb676aaeaec6bca9c21795}

#### `public `[`property](#classcppproperties_1_1property)< PgColor_t >::bind< [Button`](#class_ph_widgets_1_1_button)`, &Button::getArmColor, &Button::setArmColor > `[`ArmColor`](#class_ph_widgets_1_1_button_1a18ad594f866e00f99a98d45977865051) {#class_ph_widgets_1_1_button_1a18ad594f866e00f99a98d45977865051}

#### `public  `[`Button`](#class_ph_widgets_1_1_button_1a395e571f578ef70b0fa482aa6f3de69c)`(int abn)` {#class_ph_widgets_1_1_button_1a395e571f578ef70b0fa482aa6f3de69c}

#### `public  `[`Button`](#class_ph_widgets_1_1_button_1aa3e73bf53aec5dc27fbb58c818996abd)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_button_1aa3e73bf53aec5dc27fbb58c818996abd}

#### `public  `[`Button`](#class_ph_widgets_1_1_button_1abb2d2808750b494cc17677246c831147)`(const `[`Button`](#class_ph_widgets_1_1_button)` & rhs)` {#class_ph_widgets_1_1_button_1abb2d2808750b494cc17677246c831147}

#### `public `[`Button`](#class_ph_widgets_1_1_button)` & `[`operator=`](#class_ph_widgets_1_1_button_1a6d54cee3aecd026db3541686774a053b)`(const `[`Button`](#class_ph_widgets_1_1_button)` & rhs)` {#class_ph_widgets_1_1_button_1a6d54cee3aecd026db3541686774a053b}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_button_1a4bd4f650e382a7a5501a12dfb7a6b714)`()` {#class_ph_widgets_1_1_button_1a4bd4f650e382a7a5501a12dfb7a6b714}

#### `protected void `[`setArmColor`](#class_ph_widgets_1_1_button_1aabb7c22336f7dba1637cf6752027c617)`(PgColor_t)` {#class_ph_widgets_1_1_button_1aabb7c22336f7dba1637cf6752027c617}

#### `protected PgColor_t `[`getArmColor`](#class_ph_widgets_1_1_button_1ad1a569cd4931ab5602b568510e59112f)`() const` {#class_ph_widgets_1_1_button_1ad1a569cd4931ab5602b568510e59112f}

# class `PhWidgets::Compound` {#class_ph_widgets_1_1_compound}

```
class PhWidgets::Compound
  : public PhWidgets::Container
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public  `[`Compound`](#class_ph_widgets_1_1_compound_1a1eeaeea30ea1e02d0ecd440699fa5e23)`(int abn)` | 
`public  `[`Compound`](#class_ph_widgets_1_1_compound_1a9df09767f24a54ef7e3d645071811a45)`(PtWidget_t * wdg)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_compound_1a01bcfe1b8f3ca97dd29e5ee0c906e659)`()` | 

## Members

#### `public  `[`Compound`](#class_ph_widgets_1_1_compound_1a1eeaeea30ea1e02d0ecd440699fa5e23)`(int abn)` {#class_ph_widgets_1_1_compound_1a1eeaeea30ea1e02d0ecd440699fa5e23}

#### `public  `[`Compound`](#class_ph_widgets_1_1_compound_1a9df09767f24a54ef7e3d645071811a45)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_compound_1a9df09767f24a54ef7e3d645071811a45}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_compound_1a01bcfe1b8f3ca97dd29e5ee0c906e659)`()` {#class_ph_widgets_1_1_compound_1a01bcfe1b8f3ca97dd29e5ee0c906e659}

# class `PhWidgets::Container` {#class_ph_widgets_1_1_container}

```
class PhWidgets::Container
  : public PhWidgets::Basic
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_container_1a113df6faec7f94505a628e8840e95bec) | 
`public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::child_added_removed > `[`ChildAddedRemoved`](#class_ph_widgets_1_1_container_1a33b353d03cf7e473acb84b912fe54381) | 
`public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::child_getting_focus > `[`ChildGettingFocus`](#class_ph_widgets_1_1_container_1a06d5ed84c45f61f95d757a96a1e628a2) | 
`public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::child_losing_focus > `[`ChildLosingFocus`](#class_ph_widgets_1_1_container_1aeac02d4942769e400f90908b76d98ff6) | 
`public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::layout > `[`LayoutChanged`](#class_ph_widgets_1_1_container_1a1bbcb1a80864dc2ed0bb801dd50e89c8) | 
`public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::resize > `[`Resize`](#class_ph_widgets_1_1_container_1a606f46306f3af71c3248d2fbf9d8b0c4) | 
`public  `[`Container`](#class_ph_widgets_1_1_container_1aaed57175e92deaccd641ac0c6ef3bcb8)`(int abn)` | 
`public  `[`Container`](#class_ph_widgets_1_1_container_1a34094274a0fe4689fb94df127d35f3cb)`(PtWidget_t * wdg)` | 
`public  `[`Container`](#class_ph_widgets_1_1_container_1a2e226e8fa5016d64ea663940dbf981e1)`(const `[`Container`](#class_ph_widgets_1_1_container)` & rhs)` | 
`public `[`Container`](#class_ph_widgets_1_1_container)` & `[`operator=`](#class_ph_widgets_1_1_container_1a889f597201b05eb376fca26e8600f9d6)`(const `[`Container`](#class_ph_widgets_1_1_container)` & rhs)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_container_1a21c14277a7f06e250744204c42d86347)`()` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_container_1a113df6faec7f94505a628e8840e95bec) {#class_ph_widgets_1_1_container_1a113df6faec7f94505a628e8840e95bec}

#### `public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::child_added_removed > `[`ChildAddedRemoved`](#class_ph_widgets_1_1_container_1a33b353d03cf7e473acb84b912fe54381) {#class_ph_widgets_1_1_container_1a33b353d03cf7e473acb84b912fe54381}

#### `public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::child_getting_focus > `[`ChildGettingFocus`](#class_ph_widgets_1_1_container_1a06d5ed84c45f61f95d757a96a1e628a2) {#class_ph_widgets_1_1_container_1a06d5ed84c45f61f95d757a96a1e628a2}

#### `public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::child_losing_focus > `[`ChildLosingFocus`](#class_ph_widgets_1_1_container_1aeac02d4942769e400f90908b76d98ff6) {#class_ph_widgets_1_1_container_1aeac02d4942769e400f90908b76d98ff6}

#### `public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::layout > `[`LayoutChanged`](#class_ph_widgets_1_1_container_1a1bbcb1a80864dc2ed0bb801dd50e89c8) {#class_ph_widgets_1_1_container_1a1bbcb1a80864dc2ed0bb801dd50e89c8}

#### `public phwidgets_event< `[`Container`](#class_ph_widgets_1_1_container)`, Container::Callbacks::resize > `[`Resize`](#class_ph_widgets_1_1_container_1a606f46306f3af71c3248d2fbf9d8b0c4) {#class_ph_widgets_1_1_container_1a606f46306f3af71c3248d2fbf9d8b0c4}

#### `public  `[`Container`](#class_ph_widgets_1_1_container_1aaed57175e92deaccd641ac0c6ef3bcb8)`(int abn)` {#class_ph_widgets_1_1_container_1aaed57175e92deaccd641ac0c6ef3bcb8}

#### `public  `[`Container`](#class_ph_widgets_1_1_container_1a34094274a0fe4689fb94df127d35f3cb)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_container_1a34094274a0fe4689fb94df127d35f3cb}

#### `public  `[`Container`](#class_ph_widgets_1_1_container_1a2e226e8fa5016d64ea663940dbf981e1)`(const `[`Container`](#class_ph_widgets_1_1_container)` & rhs)` {#class_ph_widgets_1_1_container_1a2e226e8fa5016d64ea663940dbf981e1}

#### `public `[`Container`](#class_ph_widgets_1_1_container)` & `[`operator=`](#class_ph_widgets_1_1_container_1a889f597201b05eb376fca26e8600f9d6)`(const `[`Container`](#class_ph_widgets_1_1_container)` & rhs)` {#class_ph_widgets_1_1_container_1a889f597201b05eb376fca26e8600f9d6}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_container_1a21c14277a7f06e250744204c42d86347)`()` {#class_ph_widgets_1_1_container_1a21c14277a7f06e250744204c42d86347}

# class `PhWidgets::Label` {#class_ph_widgets_1_1_label}

```
class PhWidgets::Label
  : public PhWidgets::Basic
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_label_1a1458080036dcd6027b53268b5c17d835) | 
`public `[`property](#classcppproperties_1_1property)< std::string >::bind< [Label`](#class_ph_widgets_1_1_label)`, &Label::getCaption, &Label::setCaption > `[`Caption`](#class_ph_widgets_1_1_label_1a0aacb570cbd38a2472a878ede2987c57) | 
`public `[`property](#classcppproperties_1_1property)< PgColor_t >::bind< [Label`](#class_ph_widgets_1_1_label)`, &Label::getBalloonColor, &Label::setBalloonColor > `[`BalloonColor`](#class_ph_widgets_1_1_label_1a301ed9a953c354f7933c1fdbf7c38e5d) | 
`public  `[`Label`](#class_ph_widgets_1_1_label_1ae1398450cbd789a6c57ea5815dfa0f04)`(int abn)` | 
`public  `[`Label`](#class_ph_widgets_1_1_label_1a1a0cf412448e1744b7b9bdc9b9fcdc7b)`(PtWidget_t * wdg)` | 
`public  `[`Label`](#class_ph_widgets_1_1_label_1a5dbec9a1fc22a94391fbaf3946f4ebb3)`(const `[`Label`](#class_ph_widgets_1_1_label)` &)` | 
`public `[`Label`](#class_ph_widgets_1_1_label)` & `[`operator=`](#class_ph_widgets_1_1_label_1ad9853f2962d7e0a34c4fe9ef17a243b4)`(const `[`Label`](#class_ph_widgets_1_1_label)` & rhs)` | 
`protected std::string `[`getCaption`](#class_ph_widgets_1_1_label_1a381ace5ba5b1f04ce5e1fda01eba7c9c)`() const` | 
`protected void `[`setCaption`](#class_ph_widgets_1_1_label_1adddb16fdfc5757120c5b67bd21ac71ae)`(std::string caption)` | 
`protected void `[`setBalloonColor`](#class_ph_widgets_1_1_label_1a26b13a1f982017ea490125ddd1625f69)`(PgColor_t)` | 
`protected PgColor_t `[`getBalloonColor`](#class_ph_widgets_1_1_label_1a028966f0f71988797c0671cbf5b5d9a6)`() const` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_label_1a0c979b4df221d95b2a2ce50665e38d46)`()` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_label_1a1458080036dcd6027b53268b5c17d835) {#class_ph_widgets_1_1_label_1a1458080036dcd6027b53268b5c17d835}

#### `public `[`property](#classcppproperties_1_1property)< std::string >::bind< [Label`](#class_ph_widgets_1_1_label)`, &Label::getCaption, &Label::setCaption > `[`Caption`](#class_ph_widgets_1_1_label_1a0aacb570cbd38a2472a878ede2987c57) {#class_ph_widgets_1_1_label_1a0aacb570cbd38a2472a878ede2987c57}

#### `public `[`property](#classcppproperties_1_1property)< PgColor_t >::bind< [Label`](#class_ph_widgets_1_1_label)`, &Label::getBalloonColor, &Label::setBalloonColor > `[`BalloonColor`](#class_ph_widgets_1_1_label_1a301ed9a953c354f7933c1fdbf7c38e5d) {#class_ph_widgets_1_1_label_1a301ed9a953c354f7933c1fdbf7c38e5d}

#### `public  `[`Label`](#class_ph_widgets_1_1_label_1ae1398450cbd789a6c57ea5815dfa0f04)`(int abn)` {#class_ph_widgets_1_1_label_1ae1398450cbd789a6c57ea5815dfa0f04}

#### `public  `[`Label`](#class_ph_widgets_1_1_label_1a1a0cf412448e1744b7b9bdc9b9fcdc7b)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_label_1a1a0cf412448e1744b7b9bdc9b9fcdc7b}

#### `public  `[`Label`](#class_ph_widgets_1_1_label_1a5dbec9a1fc22a94391fbaf3946f4ebb3)`(const `[`Label`](#class_ph_widgets_1_1_label)` &)` {#class_ph_widgets_1_1_label_1a5dbec9a1fc22a94391fbaf3946f4ebb3}

#### `public `[`Label`](#class_ph_widgets_1_1_label)` & `[`operator=`](#class_ph_widgets_1_1_label_1ad9853f2962d7e0a34c4fe9ef17a243b4)`(const `[`Label`](#class_ph_widgets_1_1_label)` & rhs)` {#class_ph_widgets_1_1_label_1ad9853f2962d7e0a34c4fe9ef17a243b4}

#### `protected std::string `[`getCaption`](#class_ph_widgets_1_1_label_1a381ace5ba5b1f04ce5e1fda01eba7c9c)`() const` {#class_ph_widgets_1_1_label_1a381ace5ba5b1f04ce5e1fda01eba7c9c}

#### `protected void `[`setCaption`](#class_ph_widgets_1_1_label_1adddb16fdfc5757120c5b67bd21ac71ae)`(std::string caption)` {#class_ph_widgets_1_1_label_1adddb16fdfc5757120c5b67bd21ac71ae}

#### `protected void `[`setBalloonColor`](#class_ph_widgets_1_1_label_1a26b13a1f982017ea490125ddd1625f69)`(PgColor_t)` {#class_ph_widgets_1_1_label_1a26b13a1f982017ea490125ddd1625f69}

#### `protected PgColor_t `[`getBalloonColor`](#class_ph_widgets_1_1_label_1a028966f0f71988797c0671cbf5b5d9a6)`() const` {#class_ph_widgets_1_1_label_1a028966f0f71988797c0671cbf5b5d9a6}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_label_1a0c979b4df221d95b2a2ce50665e38d46)`()` {#class_ph_widgets_1_1_label_1a0c979b4df221d95b2a2ce50665e38d46}

# class `PhWidgets::Numeric` {#class_ph_widgets_1_1_numeric}

```
class PhWidgets::Numeric
  : public PhWidgets::Compound
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_numeric_1a9fc8220e5b44f47461baf214f98e56e4) | 
`public  `[`Numeric`](#class_ph_widgets_1_1_numeric_1a4f42159201f720b553ef0ff15ce867c8)`(int abn)` | 
`public  `[`Numeric`](#class_ph_widgets_1_1_numeric_1a41e1ed7c2eae4f8901226f30b164b67e)`(PtWidget_t * wdg)` | 
`public  `[`Numeric`](#class_ph_widgets_1_1_numeric_1ad2172e01dde0ceae638c6dbf239e10de)`(const `[`Numeric`](#class_ph_widgets_1_1_numeric)` & rhs)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_numeric_1ae675b5ed0ba73a5ac4270faad93198de)`()` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_numeric_1a9fc8220e5b44f47461baf214f98e56e4) {#class_ph_widgets_1_1_numeric_1a9fc8220e5b44f47461baf214f98e56e4}

#### `public  `[`Numeric`](#class_ph_widgets_1_1_numeric_1a4f42159201f720b553ef0ff15ce867c8)`(int abn)` {#class_ph_widgets_1_1_numeric_1a4f42159201f720b553ef0ff15ce867c8}

#### `public  `[`Numeric`](#class_ph_widgets_1_1_numeric_1a41e1ed7c2eae4f8901226f30b164b67e)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_numeric_1a41e1ed7c2eae4f8901226f30b164b67e}

#### `public  `[`Numeric`](#class_ph_widgets_1_1_numeric_1ad2172e01dde0ceae638c6dbf239e10de)`(const `[`Numeric`](#class_ph_widgets_1_1_numeric)` & rhs)` {#class_ph_widgets_1_1_numeric_1ad2172e01dde0ceae638c6dbf239e10de}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_numeric_1ae675b5ed0ba73a5ac4270faad93198de)`()` {#class_ph_widgets_1_1_numeric_1ae675b5ed0ba73a5ac4270faad93198de}

# class `PhWidgets::NumericFloat` {#class_ph_widgets_1_1_numeric_float}

```
class PhWidgets::NumericFloat
  : public PhWidgets::Numeric
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_numeric_float_1a909a5fd69cec31b4d2ebb97a80dfd48a) | 
`public `[`property](#classcppproperties_1_1property)< double >::bind< [NumericFloat`](#class_ph_widgets_1_1_numeric_float)`, &NumericFloat::getValue, &NumericFloat::setValue > `[`Value`](#class_ph_widgets_1_1_numeric_float_1a8b2208f23dbed79e3496706ef4e36d86) | 
`public `[`property](#classcppproperties_1_1property)< double >::bind< [NumericFloat`](#class_ph_widgets_1_1_numeric_float)`, &NumericFloat::getMaxValue, &NumericFloat::setMaxValue > `[`MaxValue`](#class_ph_widgets_1_1_numeric_float_1a5f5a9e7c4d04dcc9e4909a6fe65e0725) | 
`public `[`property](#classcppproperties_1_1property)< double >::bind< [NumericFloat`](#class_ph_widgets_1_1_numeric_float)`, &NumericFloat::getMinValue, &NumericFloat::setMinValue > `[`MinValue`](#class_ph_widgets_1_1_numeric_float_1a28bbfb2b2773f9888b4e6fb476ad0ece) | 
`public phwidgets_event< `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float)`, NumericFloat::Callbacks::numeric_changed > `[`NumericChanged`](#class_ph_widgets_1_1_numeric_float_1a38350b80568e640db091b435bdd421b8) | 
`public  `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float_1a38eb7b2e2b5a0ec428e712076389d215)`(int abn)` | 
`public  `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float_1a9fdb65607e447496a608cb8a080b5c92)`(PtWidget_t * wdg)` | 
`public  `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float_1ab54ebec3e81c0003695a62cfd9169578)`(const `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float)` &)` | 
`public `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float)` & `[`operator=`](#class_ph_widgets_1_1_numeric_float_1a5d6028c4b9da39ce756e54e20ed49c42)`(const `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float)` & rhs)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_numeric_float_1a76fdca34d40a5d007c35a00e36104f62)`()` | 
`protected double `[`getValue`](#class_ph_widgets_1_1_numeric_float_1a62090c6c256fb9d87c24cbd520d2dcae)`() const` | 
`protected void `[`setValue`](#class_ph_widgets_1_1_numeric_float_1a28f05c748c61758eb69c15dab3bcb8e3)`(double val)` | 
`protected double `[`getMaxValue`](#class_ph_widgets_1_1_numeric_float_1ad941aadd239992c1aa7ba0b441a95dea)`() const` | 
`protected void `[`setMaxValue`](#class_ph_widgets_1_1_numeric_float_1ac783cf913bf089813a4b597294c0a04d)`(double val)` | 
`protected double `[`getMinValue`](#class_ph_widgets_1_1_numeric_float_1a409df41a3ad46d5a54e681c68a11fcae)`() const` | 
`protected void `[`setMinValue`](#class_ph_widgets_1_1_numeric_float_1ac52a33dbd795ee5b6036b2606f41c343)`(double val)` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_numeric_float_1a909a5fd69cec31b4d2ebb97a80dfd48a) {#class_ph_widgets_1_1_numeric_float_1a909a5fd69cec31b4d2ebb97a80dfd48a}

#### `public `[`property](#classcppproperties_1_1property)< double >::bind< [NumericFloat`](#class_ph_widgets_1_1_numeric_float)`, &NumericFloat::getValue, &NumericFloat::setValue > `[`Value`](#class_ph_widgets_1_1_numeric_float_1a8b2208f23dbed79e3496706ef4e36d86) {#class_ph_widgets_1_1_numeric_float_1a8b2208f23dbed79e3496706ef4e36d86}

#### `public `[`property](#classcppproperties_1_1property)< double >::bind< [NumericFloat`](#class_ph_widgets_1_1_numeric_float)`, &NumericFloat::getMaxValue, &NumericFloat::setMaxValue > `[`MaxValue`](#class_ph_widgets_1_1_numeric_float_1a5f5a9e7c4d04dcc9e4909a6fe65e0725) {#class_ph_widgets_1_1_numeric_float_1a5f5a9e7c4d04dcc9e4909a6fe65e0725}

#### `public `[`property](#classcppproperties_1_1property)< double >::bind< [NumericFloat`](#class_ph_widgets_1_1_numeric_float)`, &NumericFloat::getMinValue, &NumericFloat::setMinValue > `[`MinValue`](#class_ph_widgets_1_1_numeric_float_1a28bbfb2b2773f9888b4e6fb476ad0ece) {#class_ph_widgets_1_1_numeric_float_1a28bbfb2b2773f9888b4e6fb476ad0ece}

#### `public phwidgets_event< `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float)`, NumericFloat::Callbacks::numeric_changed > `[`NumericChanged`](#class_ph_widgets_1_1_numeric_float_1a38350b80568e640db091b435bdd421b8) {#class_ph_widgets_1_1_numeric_float_1a38350b80568e640db091b435bdd421b8}

#### `public  `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float_1a38eb7b2e2b5a0ec428e712076389d215)`(int abn)` {#class_ph_widgets_1_1_numeric_float_1a38eb7b2e2b5a0ec428e712076389d215}

#### `public  `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float_1a9fdb65607e447496a608cb8a080b5c92)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_numeric_float_1a9fdb65607e447496a608cb8a080b5c92}

#### `public  `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float_1ab54ebec3e81c0003695a62cfd9169578)`(const `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float)` &)` {#class_ph_widgets_1_1_numeric_float_1ab54ebec3e81c0003695a62cfd9169578}

#### `public `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float)` & `[`operator=`](#class_ph_widgets_1_1_numeric_float_1a5d6028c4b9da39ce756e54e20ed49c42)`(const `[`NumericFloat`](#class_ph_widgets_1_1_numeric_float)` & rhs)` {#class_ph_widgets_1_1_numeric_float_1a5d6028c4b9da39ce756e54e20ed49c42}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_numeric_float_1a76fdca34d40a5d007c35a00e36104f62)`()` {#class_ph_widgets_1_1_numeric_float_1a76fdca34d40a5d007c35a00e36104f62}

#### `protected double `[`getValue`](#class_ph_widgets_1_1_numeric_float_1a62090c6c256fb9d87c24cbd520d2dcae)`() const` {#class_ph_widgets_1_1_numeric_float_1a62090c6c256fb9d87c24cbd520d2dcae}

#### `protected void `[`setValue`](#class_ph_widgets_1_1_numeric_float_1a28f05c748c61758eb69c15dab3bcb8e3)`(double val)` {#class_ph_widgets_1_1_numeric_float_1a28f05c748c61758eb69c15dab3bcb8e3}

#### `protected double `[`getMaxValue`](#class_ph_widgets_1_1_numeric_float_1ad941aadd239992c1aa7ba0b441a95dea)`() const` {#class_ph_widgets_1_1_numeric_float_1ad941aadd239992c1aa7ba0b441a95dea}

#### `protected void `[`setMaxValue`](#class_ph_widgets_1_1_numeric_float_1ac783cf913bf089813a4b597294c0a04d)`(double val)` {#class_ph_widgets_1_1_numeric_float_1ac783cf913bf089813a4b597294c0a04d}

#### `protected double `[`getMinValue`](#class_ph_widgets_1_1_numeric_float_1a409df41a3ad46d5a54e681c68a11fcae)`() const` {#class_ph_widgets_1_1_numeric_float_1a409df41a3ad46d5a54e681c68a11fcae}

#### `protected void `[`setMinValue`](#class_ph_widgets_1_1_numeric_float_1ac52a33dbd795ee5b6036b2606f41c343)`(double val)` {#class_ph_widgets_1_1_numeric_float_1ac52a33dbd795ee5b6036b2606f41c343}

# class `PhWidgets::NumericInteger` {#class_ph_widgets_1_1_numeric_integer}

```
class PhWidgets::NumericInteger
  : public PhWidgets::Numeric
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_numeric_integer_1af9c931de762d4701ce39b8de649ab8ee) | 
`public `[`property](#classcppproperties_1_1property)< int >::bind< [NumericInteger`](#class_ph_widgets_1_1_numeric_integer)`, &NumericInteger::getValue, &NumericInteger::setValue > `[`Value`](#class_ph_widgets_1_1_numeric_integer_1a51ae12517f8df2fcf5e3d27d24041e40) | 
`public `[`property](#classcppproperties_1_1property)< int >::bind< [NumericInteger`](#class_ph_widgets_1_1_numeric_integer)`, &NumericInteger::getMaxValue, &NumericInteger::setMaxValue > `[`MaxValue`](#class_ph_widgets_1_1_numeric_integer_1ab2c0c995d7488e509cfc860f1386e9fd) | 
`public `[`property](#classcppproperties_1_1property)< int >::bind< [NumericInteger`](#class_ph_widgets_1_1_numeric_integer)`, &NumericInteger::getMinValue, &NumericInteger::setMinValue > `[`MinValue`](#class_ph_widgets_1_1_numeric_integer_1a30ff385b8085b86eaa7221c469903fb7) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [NumericInteger`](#class_ph_widgets_1_1_numeric_integer)`, NumericInteger::Callbacks::numeric_changed > `[`NumericChanged`](#class_ph_widgets_1_1_numeric_integer_1a3ca766e98b682a9debe80aa19cf5fc8d) | 
`public  `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer_1ae47ad276a9a9c73694ab198cc1644cc2)`(int abn)` | 
`public  `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer_1ac2d577f84178d1f66512659d785e828e)`(PtWidget_t * wdg)` | 
`public  `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer_1af77984312896deb0fb56bb83cd008d51)`(const `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer)` &)` | 
`public `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer)` & `[`operator=`](#class_ph_widgets_1_1_numeric_integer_1a15e7634d32e1669f6340add0492e3dbf)`(const `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer)` & rhs)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_numeric_integer_1a17f6354d29f6972180b681fef64a4c0c)`()` | 
`protected int `[`getValue`](#class_ph_widgets_1_1_numeric_integer_1ad3232a39058fd903bd8a39b77f3f02a6)`() const` | 
`protected void `[`setValue`](#class_ph_widgets_1_1_numeric_integer_1a75826e802cf83e8b51690f222079f2ec)`(int)` | 
`protected int `[`getMaxValue`](#class_ph_widgets_1_1_numeric_integer_1ab0f4075dfe9169be984b0c16078ebb2f)`() const` | 
`protected void `[`setMaxValue`](#class_ph_widgets_1_1_numeric_integer_1a1398cac6e8dc4786971e61b68add5c86)`(int)` | 
`protected int `[`getMinValue`](#class_ph_widgets_1_1_numeric_integer_1a556a36e733e5d384043717ba26fafb4e)`() const` | 
`protected void `[`setMinValue`](#class_ph_widgets_1_1_numeric_integer_1a2fe27b524da43c3bc8ecd5027d25f264)`(int)` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_numeric_integer_1af9c931de762d4701ce39b8de649ab8ee) {#class_ph_widgets_1_1_numeric_integer_1af9c931de762d4701ce39b8de649ab8ee}

#### `public `[`property](#classcppproperties_1_1property)< int >::bind< [NumericInteger`](#class_ph_widgets_1_1_numeric_integer)`, &NumericInteger::getValue, &NumericInteger::setValue > `[`Value`](#class_ph_widgets_1_1_numeric_integer_1a51ae12517f8df2fcf5e3d27d24041e40) {#class_ph_widgets_1_1_numeric_integer_1a51ae12517f8df2fcf5e3d27d24041e40}

#### `public `[`property](#classcppproperties_1_1property)< int >::bind< [NumericInteger`](#class_ph_widgets_1_1_numeric_integer)`, &NumericInteger::getMaxValue, &NumericInteger::setMaxValue > `[`MaxValue`](#class_ph_widgets_1_1_numeric_integer_1ab2c0c995d7488e509cfc860f1386e9fd) {#class_ph_widgets_1_1_numeric_integer_1ab2c0c995d7488e509cfc860f1386e9fd}

#### `public `[`property](#classcppproperties_1_1property)< int >::bind< [NumericInteger`](#class_ph_widgets_1_1_numeric_integer)`, &NumericInteger::getMinValue, &NumericInteger::setMinValue > `[`MinValue`](#class_ph_widgets_1_1_numeric_integer_1a30ff385b8085b86eaa7221c469903fb7) {#class_ph_widgets_1_1_numeric_integer_1a30ff385b8085b86eaa7221c469903fb7}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [NumericInteger`](#class_ph_widgets_1_1_numeric_integer)`, NumericInteger::Callbacks::numeric_changed > `[`NumericChanged`](#class_ph_widgets_1_1_numeric_integer_1a3ca766e98b682a9debe80aa19cf5fc8d) {#class_ph_widgets_1_1_numeric_integer_1a3ca766e98b682a9debe80aa19cf5fc8d}

#### `public  `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer_1ae47ad276a9a9c73694ab198cc1644cc2)`(int abn)` {#class_ph_widgets_1_1_numeric_integer_1ae47ad276a9a9c73694ab198cc1644cc2}

#### `public  `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer_1ac2d577f84178d1f66512659d785e828e)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_numeric_integer_1ac2d577f84178d1f66512659d785e828e}

#### `public  `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer_1af77984312896deb0fb56bb83cd008d51)`(const `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer)` &)` {#class_ph_widgets_1_1_numeric_integer_1af77984312896deb0fb56bb83cd008d51}

#### `public `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer)` & `[`operator=`](#class_ph_widgets_1_1_numeric_integer_1a15e7634d32e1669f6340add0492e3dbf)`(const `[`NumericInteger`](#class_ph_widgets_1_1_numeric_integer)` & rhs)` {#class_ph_widgets_1_1_numeric_integer_1a15e7634d32e1669f6340add0492e3dbf}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_numeric_integer_1a17f6354d29f6972180b681fef64a4c0c)`()` {#class_ph_widgets_1_1_numeric_integer_1a17f6354d29f6972180b681fef64a4c0c}

#### `protected int `[`getValue`](#class_ph_widgets_1_1_numeric_integer_1ad3232a39058fd903bd8a39b77f3f02a6)`() const` {#class_ph_widgets_1_1_numeric_integer_1ad3232a39058fd903bd8a39b77f3f02a6}

#### `protected void `[`setValue`](#class_ph_widgets_1_1_numeric_integer_1a75826e802cf83e8b51690f222079f2ec)`(int)` {#class_ph_widgets_1_1_numeric_integer_1a75826e802cf83e8b51690f222079f2ec}

#### `protected int `[`getMaxValue`](#class_ph_widgets_1_1_numeric_integer_1ab0f4075dfe9169be984b0c16078ebb2f)`() const` {#class_ph_widgets_1_1_numeric_integer_1ab0f4075dfe9169be984b0c16078ebb2f}

#### `protected void `[`setMaxValue`](#class_ph_widgets_1_1_numeric_integer_1a1398cac6e8dc4786971e61b68add5c86)`(int)` {#class_ph_widgets_1_1_numeric_integer_1a1398cac6e8dc4786971e61b68add5c86}

#### `protected int `[`getMinValue`](#class_ph_widgets_1_1_numeric_integer_1a556a36e733e5d384043717ba26fafb4e)`() const` {#class_ph_widgets_1_1_numeric_integer_1a556a36e733e5d384043717ba26fafb4e}

#### `protected void `[`setMinValue`](#class_ph_widgets_1_1_numeric_integer_1a2fe27b524da43c3bc8ecd5027d25f264)`(int)` {#class_ph_widgets_1_1_numeric_integer_1a2fe27b524da43c3bc8ecd5027d25f264}

# class `PhWidgets::OnOffButton` {#class_ph_widgets_1_1_on_off_button}

```
class PhWidgets::OnOffButton
  : public PhWidgets::Button
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_on_off_button_1ad6252159ffb086f86c49a43aa9039c71) | 
`public `[`property](#classcppproperties_1_1property)< bool >::bind< [OnOffButton`](#class_ph_widgets_1_1_on_off_button)`, &OnOffButton::getChecked, &OnOffButton::setChecked > `[`Checked`](#class_ph_widgets_1_1_on_off_button_1a0ef1d966c5b56370ce6ebc7a4b165704) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [OnOffButton`](#class_ph_widgets_1_1_on_off_button)`, OnOffButton::Callbacks::new_value > `[`NewValue`](#class_ph_widgets_1_1_on_off_button_1ad2ca5db307e400c92ed766a0a94c0623) | 
`public  `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button_1a0fb4a3d66dab458ee8505e65aa54f9d1)`(int abn)` | 
`public  `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button_1a25eb87ba252017a74e2aa91a94c72c29)`(PtWidget_t * wdg)` | 
`public  `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button_1a743144d4f4deae7dd3b9046e3e332974)`(const `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button)` &)` | 
`public `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button)` & `[`operator=`](#class_ph_widgets_1_1_on_off_button_1aebda7772d8e33f7ace2bd391ca518e23)`(const `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button)` & rhs)` | 
`public void `[`Check`](#class_ph_widgets_1_1_on_off_button_1a333868f761bdc2569253809c77e0f5d5)`(bool val)` | 
`public void `[`Uncheck`](#class_ph_widgets_1_1_on_off_button_1a1c27f95811386989e7c94fca87e93b63)`(bool val)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_on_off_button_1a5157c70c64a4bcfdcbb6be3037ea4e8b)`()` | 
`protected void `[`setChecked`](#class_ph_widgets_1_1_on_off_button_1aaf9626727b0b1956558735a55d887211)`(bool val)` | 
`protected bool `[`getChecked`](#class_ph_widgets_1_1_on_off_button_1af7001d3a7cff2bc9bb79938b09756f0c)`() const` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_on_off_button_1ad6252159ffb086f86c49a43aa9039c71) {#class_ph_widgets_1_1_on_off_button_1ad6252159ffb086f86c49a43aa9039c71}

#### `public `[`property](#classcppproperties_1_1property)< bool >::bind< [OnOffButton`](#class_ph_widgets_1_1_on_off_button)`, &OnOffButton::getChecked, &OnOffButton::setChecked > `[`Checked`](#class_ph_widgets_1_1_on_off_button_1a0ef1d966c5b56370ce6ebc7a4b165704) {#class_ph_widgets_1_1_on_off_button_1a0ef1d966c5b56370ce6ebc7a4b165704}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [OnOffButton`](#class_ph_widgets_1_1_on_off_button)`, OnOffButton::Callbacks::new_value > `[`NewValue`](#class_ph_widgets_1_1_on_off_button_1ad2ca5db307e400c92ed766a0a94c0623) {#class_ph_widgets_1_1_on_off_button_1ad2ca5db307e400c92ed766a0a94c0623}

#### `public  `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button_1a0fb4a3d66dab458ee8505e65aa54f9d1)`(int abn)` {#class_ph_widgets_1_1_on_off_button_1a0fb4a3d66dab458ee8505e65aa54f9d1}

#### `public  `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button_1a25eb87ba252017a74e2aa91a94c72c29)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_on_off_button_1a25eb87ba252017a74e2aa91a94c72c29}

#### `public  `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button_1a743144d4f4deae7dd3b9046e3e332974)`(const `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button)` &)` {#class_ph_widgets_1_1_on_off_button_1a743144d4f4deae7dd3b9046e3e332974}

#### `public `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button)` & `[`operator=`](#class_ph_widgets_1_1_on_off_button_1aebda7772d8e33f7ace2bd391ca518e23)`(const `[`OnOffButton`](#class_ph_widgets_1_1_on_off_button)` & rhs)` {#class_ph_widgets_1_1_on_off_button_1aebda7772d8e33f7ace2bd391ca518e23}

#### `public void `[`Check`](#class_ph_widgets_1_1_on_off_button_1a333868f761bdc2569253809c77e0f5d5)`(bool val)` {#class_ph_widgets_1_1_on_off_button_1a333868f761bdc2569253809c77e0f5d5}

#### `public void `[`Uncheck`](#class_ph_widgets_1_1_on_off_button_1a1c27f95811386989e7c94fca87e93b63)`(bool val)` {#class_ph_widgets_1_1_on_off_button_1a1c27f95811386989e7c94fca87e93b63}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_on_off_button_1a5157c70c64a4bcfdcbb6be3037ea4e8b)`()` {#class_ph_widgets_1_1_on_off_button_1a5157c70c64a4bcfdcbb6be3037ea4e8b}

#### `protected void `[`setChecked`](#class_ph_widgets_1_1_on_off_button_1aaf9626727b0b1956558735a55d887211)`(bool val)` {#class_ph_widgets_1_1_on_off_button_1aaf9626727b0b1956558735a55d887211}

#### `protected bool `[`getChecked`](#class_ph_widgets_1_1_on_off_button_1af7001d3a7cff2bc9bb79938b09756f0c)`() const` {#class_ph_widgets_1_1_on_off_button_1af7001d3a7cff2bc9bb79938b09756f0c}

# class `PhWidgets::Text` {#class_ph_widgets_1_1_text}

```
class PhWidgets::Text
  : public PhWidgets::Label
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_text_1acc4227ded2c2a0ca42dce461a81b412d) | 
`public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::modify_notify > `[`ModifyNotify`](#class_ph_widgets_1_1_text_1a55e993e017eb2c51773fe97cd5a09b0b) | 
`public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::modify_verify > `[`ModifyVerify`](#class_ph_widgets_1_1_text_1abba2e3590f6bb1ae92428633a65ccb49) | 
`public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::motion_notify > `[`MotionNotify`](#class_ph_widgets_1_1_text_1aa96f7b44f5ae553d1cd710f2ba634905) | 
`public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::motion_verify > `[`MotionVerify`](#class_ph_widgets_1_1_text_1ae8fa5432d4ee6e0fdd7d9e86bac0000f) | 
`public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::text_changed > `[`TextChanged`](#class_ph_widgets_1_1_text_1a63387811fc3df7bc8d7e4853cb25adf9) | 
`public  `[`Text`](#class_ph_widgets_1_1_text_1a87c9edc9c645019854a36f11ea7d3e48)`(int abn)` | 
`public  `[`Text`](#class_ph_widgets_1_1_text_1ade2efe14c0badc5aa65dadbe5121d10f)`(PtWidget_t * wdg)` | 
`public  `[`Text`](#class_ph_widgets_1_1_text_1afd8bce12c69888475b5f1434aa8e4b96)`(const `[`Text`](#class_ph_widgets_1_1_text)` & rhs)` | 
`public `[`Text`](#class_ph_widgets_1_1_text)` & `[`operator=`](#class_ph_widgets_1_1_text_1a51e2c2a0ad04330c8535875fe1bf943c)`(const `[`Text`](#class_ph_widgets_1_1_text)` & rhs)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_text_1a3ffedca3015288fefb6359b19b0d449a)`()` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_text_1acc4227ded2c2a0ca42dce461a81b412d) {#class_ph_widgets_1_1_text_1acc4227ded2c2a0ca42dce461a81b412d}

#### `public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::modify_notify > `[`ModifyNotify`](#class_ph_widgets_1_1_text_1a55e993e017eb2c51773fe97cd5a09b0b) {#class_ph_widgets_1_1_text_1a55e993e017eb2c51773fe97cd5a09b0b}

#### `public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::modify_verify > `[`ModifyVerify`](#class_ph_widgets_1_1_text_1abba2e3590f6bb1ae92428633a65ccb49) {#class_ph_widgets_1_1_text_1abba2e3590f6bb1ae92428633a65ccb49}

#### `public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::motion_notify > `[`MotionNotify`](#class_ph_widgets_1_1_text_1aa96f7b44f5ae553d1cd710f2ba634905) {#class_ph_widgets_1_1_text_1aa96f7b44f5ae553d1cd710f2ba634905}

#### `public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::motion_verify > `[`MotionVerify`](#class_ph_widgets_1_1_text_1ae8fa5432d4ee6e0fdd7d9e86bac0000f) {#class_ph_widgets_1_1_text_1ae8fa5432d4ee6e0fdd7d9e86bac0000f}

#### `public phwidgets_event< `[`Text`](#class_ph_widgets_1_1_text)`, Text::Callbacks::text_changed > `[`TextChanged`](#class_ph_widgets_1_1_text_1a63387811fc3df7bc8d7e4853cb25adf9) {#class_ph_widgets_1_1_text_1a63387811fc3df7bc8d7e4853cb25adf9}

#### `public  `[`Text`](#class_ph_widgets_1_1_text_1a87c9edc9c645019854a36f11ea7d3e48)`(int abn)` {#class_ph_widgets_1_1_text_1a87c9edc9c645019854a36f11ea7d3e48}

#### `public  `[`Text`](#class_ph_widgets_1_1_text_1ade2efe14c0badc5aa65dadbe5121d10f)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_text_1ade2efe14c0badc5aa65dadbe5121d10f}

#### `public  `[`Text`](#class_ph_widgets_1_1_text_1afd8bce12c69888475b5f1434aa8e4b96)`(const `[`Text`](#class_ph_widgets_1_1_text)` & rhs)` {#class_ph_widgets_1_1_text_1afd8bce12c69888475b5f1434aa8e4b96}

#### `public `[`Text`](#class_ph_widgets_1_1_text)` & `[`operator=`](#class_ph_widgets_1_1_text_1a51e2c2a0ad04330c8535875fe1bf943c)`(const `[`Text`](#class_ph_widgets_1_1_text)` & rhs)` {#class_ph_widgets_1_1_text_1a51e2c2a0ad04330c8535875fe1bf943c}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_text_1a3ffedca3015288fefb6359b19b0d449a)`()` {#class_ph_widgets_1_1_text_1a3ffedca3015288fefb6359b19b0d449a}

# class `PhWidgets::Timer` {#class_ph_widgets_1_1_timer}

```
class PhWidgets::Timer
  : protected PhWidgets::Widget
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_timer_1acf082dcda938f796a0a0b82544108bc8) | 
`public `[`property](#classcppproperties_1_1property)< unsigned long >::bind< [Timer`](#class_ph_widgets_1_1_timer)`, &Timer::getInitial, &Timer::setInitial > `[`Initial`](#class_ph_widgets_1_1_timer_1a718fa07d2baf9d2c32b171fb4132171e) | 
`public `[`property](#classcppproperties_1_1property)< unsigned long >::bind< [Timer`](#class_ph_widgets_1_1_timer)`, &Timer::getRepeat, &Timer::setRepeat > `[`Interval`](#class_ph_widgets_1_1_timer_1a106e0592cb26b7719229a0eeceda8712) | 
`public phwidgets_event< `[`Timer`](#class_ph_widgets_1_1_timer)`, Timer::Callbacks::timer_activate > `[`Activate`](#class_ph_widgets_1_1_timer_1acefc55964aa3a910a12f53aa18279694) | 
`public  `[`Timer`](#class_ph_widgets_1_1_timer_1a7af80a64a43a55858122ae210002863e)`(int abn)` | 
`public  `[`Timer`](#class_ph_widgets_1_1_timer_1abf12700ce1b3c3eeb82df192c29901c2)`(PtWidget_t * wdg)` | 
`public  `[`Timer`](#class_ph_widgets_1_1_timer_1a554056955636c11b45e32867016711dc)`(const `[`Timer`](#class_ph_widgets_1_1_timer)` & rhs)` | 
`public `[`Timer`](#class_ph_widgets_1_1_timer)` & `[`operator=`](#class_ph_widgets_1_1_timer_1ac944712dc0b1f001270aad345e04e872)`(const `[`Timer`](#class_ph_widgets_1_1_timer)` & rhs)` | 
`public void `[`OnActivate`](#class_ph_widgets_1_1_timer_1af3b4b229762a96c489e1bf4625987f46)`(PtCallbackInfo_t * info)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_timer_1ae6a6b8c6f116e7308c68ce11459658fe)`()` | 
`protected void `[`setInitial`](#class_ph_widgets_1_1_timer_1a42a84614e21db9be25bb9c7cccf57d82)`(unsigned long)` | 
`protected unsigned long `[`getInitial`](#class_ph_widgets_1_1_timer_1a2ec3080acf67dd668bd114aea2fc660a)`() const` | 
`protected void `[`setRepeat`](#class_ph_widgets_1_1_timer_1a3a9339fb36898cfa8d697ed98c949cbf)`(unsigned long)` | 
`protected unsigned long `[`getRepeat`](#class_ph_widgets_1_1_timer_1a5e7f4c5cc8a038ac2096c1224861aaed)`() const` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_timer_1acf082dcda938f796a0a0b82544108bc8) {#class_ph_widgets_1_1_timer_1acf082dcda938f796a0a0b82544108bc8}

#### `public `[`property](#classcppproperties_1_1property)< unsigned long >::bind< [Timer`](#class_ph_widgets_1_1_timer)`, &Timer::getInitial, &Timer::setInitial > `[`Initial`](#class_ph_widgets_1_1_timer_1a718fa07d2baf9d2c32b171fb4132171e) {#class_ph_widgets_1_1_timer_1a718fa07d2baf9d2c32b171fb4132171e}

#### `public `[`property](#classcppproperties_1_1property)< unsigned long >::bind< [Timer`](#class_ph_widgets_1_1_timer)`, &Timer::getRepeat, &Timer::setRepeat > `[`Interval`](#class_ph_widgets_1_1_timer_1a106e0592cb26b7719229a0eeceda8712) {#class_ph_widgets_1_1_timer_1a106e0592cb26b7719229a0eeceda8712}

#### `public phwidgets_event< `[`Timer`](#class_ph_widgets_1_1_timer)`, Timer::Callbacks::timer_activate > `[`Activate`](#class_ph_widgets_1_1_timer_1acefc55964aa3a910a12f53aa18279694) {#class_ph_widgets_1_1_timer_1acefc55964aa3a910a12f53aa18279694}

#### `public  `[`Timer`](#class_ph_widgets_1_1_timer_1a7af80a64a43a55858122ae210002863e)`(int abn)` {#class_ph_widgets_1_1_timer_1a7af80a64a43a55858122ae210002863e}

#### `public  `[`Timer`](#class_ph_widgets_1_1_timer_1abf12700ce1b3c3eeb82df192c29901c2)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_timer_1abf12700ce1b3c3eeb82df192c29901c2}

#### `public  `[`Timer`](#class_ph_widgets_1_1_timer_1a554056955636c11b45e32867016711dc)`(const `[`Timer`](#class_ph_widgets_1_1_timer)` & rhs)` {#class_ph_widgets_1_1_timer_1a554056955636c11b45e32867016711dc}

#### `public `[`Timer`](#class_ph_widgets_1_1_timer)` & `[`operator=`](#class_ph_widgets_1_1_timer_1ac944712dc0b1f001270aad345e04e872)`(const `[`Timer`](#class_ph_widgets_1_1_timer)` & rhs)` {#class_ph_widgets_1_1_timer_1ac944712dc0b1f001270aad345e04e872}

#### `public void `[`OnActivate`](#class_ph_widgets_1_1_timer_1af3b4b229762a96c489e1bf4625987f46)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_timer_1af3b4b229762a96c489e1bf4625987f46}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_timer_1ae6a6b8c6f116e7308c68ce11459658fe)`()` {#class_ph_widgets_1_1_timer_1ae6a6b8c6f116e7308c68ce11459658fe}

#### `protected void `[`setInitial`](#class_ph_widgets_1_1_timer_1a42a84614e21db9be25bb9c7cccf57d82)`(unsigned long)` {#class_ph_widgets_1_1_timer_1a42a84614e21db9be25bb9c7cccf57d82}

#### `protected unsigned long `[`getInitial`](#class_ph_widgets_1_1_timer_1a2ec3080acf67dd668bd114aea2fc660a)`() const` {#class_ph_widgets_1_1_timer_1a2ec3080acf67dd668bd114aea2fc660a}

#### `protected void `[`setRepeat`](#class_ph_widgets_1_1_timer_1a3a9339fb36898cfa8d697ed98c949cbf)`(unsigned long)` {#class_ph_widgets_1_1_timer_1a3a9339fb36898cfa8d697ed98c949cbf}

#### `protected unsigned long `[`getRepeat`](#class_ph_widgets_1_1_timer_1a5e7f4c5cc8a038ac2096c1224861aaed)`() const` {#class_ph_widgets_1_1_timer_1a5e7f4c5cc8a038ac2096c1224861aaed}

# class `PhWidgets::ToggleButton` {#class_ph_widgets_1_1_toggle_button}

```
class PhWidgets::ToggleButton
  : public PhWidgets::Button
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_toggle_button_1a91db9b7f4e285745b8b49cca30c00f56) | 
`public `[`property](#classcppproperties_1_1property)< bool >::bind< [ToggleButton`](#class_ph_widgets_1_1_toggle_button)`, &ToggleButton::getChecked, &ToggleButton::setChecked > `[`Checked`](#class_ph_widgets_1_1_toggle_button_1a6bceb3b5b8388048e49355c25e7febb5) | 
`public void `[`setChecked`](#class_ph_widgets_1_1_toggle_button_1ab4a41f2e44129206e2ad7f813bec9806)`(bool val)` | 
`public bool `[`getChecked`](#class_ph_widgets_1_1_toggle_button_1a82f011b12ef274b9fce39c90abf2318c)`() const` | 
`public  `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button_1ade5f044f36463abd180bcab40c039aae)`(int abn)` | 
`public  `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button_1a85414121d36d0e0cf5d8b68c540f28cd)`(PtWidget_t * wdg)` | 
`public  `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button_1a4ab8350ba42712442a74475420973ef6)`(const `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button)` &)` | 
`public `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button)` & `[`operator=`](#class_ph_widgets_1_1_toggle_button_1aa6ae133bb3e8fc2f31747fb5280f3d1f)`(const `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button)` & rhs)` | 
`public void `[`Check`](#class_ph_widgets_1_1_toggle_button_1a7cf5773811e26dc544973f589b03ae19)`(bool val)` | 
`public void `[`Uncheck`](#class_ph_widgets_1_1_toggle_button_1a7ef0d470de2e155e56f66030dab5f62d)`(bool val)` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_toggle_button_1a5eabaa0010fa92d402f64750f87dcacd)`()` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_toggle_button_1a91db9b7f4e285745b8b49cca30c00f56) {#class_ph_widgets_1_1_toggle_button_1a91db9b7f4e285745b8b49cca30c00f56}

#### `public `[`property](#classcppproperties_1_1property)< bool >::bind< [ToggleButton`](#class_ph_widgets_1_1_toggle_button)`, &ToggleButton::getChecked, &ToggleButton::setChecked > `[`Checked`](#class_ph_widgets_1_1_toggle_button_1a6bceb3b5b8388048e49355c25e7febb5) {#class_ph_widgets_1_1_toggle_button_1a6bceb3b5b8388048e49355c25e7febb5}

#### `public void `[`setChecked`](#class_ph_widgets_1_1_toggle_button_1ab4a41f2e44129206e2ad7f813bec9806)`(bool val)` {#class_ph_widgets_1_1_toggle_button_1ab4a41f2e44129206e2ad7f813bec9806}

#### `public bool `[`getChecked`](#class_ph_widgets_1_1_toggle_button_1a82f011b12ef274b9fce39c90abf2318c)`() const` {#class_ph_widgets_1_1_toggle_button_1a82f011b12ef274b9fce39c90abf2318c}

#### `public  `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button_1ade5f044f36463abd180bcab40c039aae)`(int abn)` {#class_ph_widgets_1_1_toggle_button_1ade5f044f36463abd180bcab40c039aae}

#### `public  `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button_1a85414121d36d0e0cf5d8b68c540f28cd)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_toggle_button_1a85414121d36d0e0cf5d8b68c540f28cd}

#### `public  `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button_1a4ab8350ba42712442a74475420973ef6)`(const `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button)` &)` {#class_ph_widgets_1_1_toggle_button_1a4ab8350ba42712442a74475420973ef6}

#### `public `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button)` & `[`operator=`](#class_ph_widgets_1_1_toggle_button_1aa6ae133bb3e8fc2f31747fb5280f3d1f)`(const `[`ToggleButton`](#class_ph_widgets_1_1_toggle_button)` & rhs)` {#class_ph_widgets_1_1_toggle_button_1aa6ae133bb3e8fc2f31747fb5280f3d1f}

#### `public void `[`Check`](#class_ph_widgets_1_1_toggle_button_1a7cf5773811e26dc544973f589b03ae19)`(bool val)` {#class_ph_widgets_1_1_toggle_button_1a7cf5773811e26dc544973f589b03ae19}

#### `public void `[`Uncheck`](#class_ph_widgets_1_1_toggle_button_1a7ef0d470de2e155e56f66030dab5f62d)`(bool val)` {#class_ph_widgets_1_1_toggle_button_1a7ef0d470de2e155e56f66030dab5f62d}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_toggle_button_1a5eabaa0010fa92d402f64750f87dcacd)`()` {#class_ph_widgets_1_1_toggle_button_1a5eabaa0010fa92d402f64750f87dcacd}

# class `PhWidgets::Widget` {#class_ph_widgets_1_1_widget}

```
class PhWidgets::Widget
  : protected PhWidgets::detail::IPtWidget
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_widget_1a7864754d3f767d782c6aa886da5c10cc) | 
`public `[`property](#classcppproperties_1_1property)< bool >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getEnabled, &Widget::setEnabled > `[`Enabled`](#class_ph_widgets_1_1_widget_1ad3ba726040db0ff4cffcda905192f250) | 
`public `[`property](#classcppproperties_1_1property)< unsigned short >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getWidth, &Widget::setWidth > `[`Width`](#class_ph_widgets_1_1_widget_1ae1f15dbfc66b76829d9986a68e71e239) | 
`public `[`property](#classcppproperties_1_1property)< unsigned short >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getHeight, &Widget::setHeight > `[`Height`](#class_ph_widgets_1_1_widget_1aadd439332d7bac78db72287526ba05cd) | 
`public `[`property](#classcppproperties_1_1property)< PhDim_t >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getDim, &Widget::setDim > `[`Size`](#class_ph_widgets_1_1_widget_1a6e49f60ffe948037c92f5e8ba97ab4f5) | 
`public `[`property](#classcppproperties_1_1property)< unsigned short >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getBevelWidth, &Widget::setBevelWidth > `[`BevelWidth`](#class_ph_widgets_1_1_widget_1aae526ae783a73b2809e0ca1eb2fb456e) | 
`public `[`property](#classcppproperties_1_1property)< std::string >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getHelpTopic, &Widget::setHelpTopic > `[`HelpTopic`](#class_ph_widgets_1_1_widget_1a410640fc73b0aa7d8343bf13cbbb2e1f) | 
`public `[`property](#classcppproperties_1_1property)< PhPoint_t >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getLocation, &Widget::setLocation > `[`Location`](#class_ph_widgets_1_1_widget_1a185eb01b846e20c7ba986da2e0663ee8) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::destroyed > `[`Destroyed`](#class_ph_widgets_1_1_widget_1af1e24b7efd98f6395b2b9013027777c0) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::blocked > `[`Blocked`](#class_ph_widgets_1_1_widget_1abc5594d08c6e0ab9da8a8962caddc665) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::dnd > `[`DragDrop`](#class_ph_widgets_1_1_widget_1a045ced187e442b6d9d7ca37412055ec9) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::is_destroyed > `[`IsDestroyed`](#class_ph_widgets_1_1_widget_1a035653a11b43dc468898fdcca8c179de) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::outbound > `[`Outbound`](#class_ph_widgets_1_1_widget_1a59e2041a2aa676a17182766438ab67a3) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::realized > `[`Realized`](#class_ph_widgets_1_1_widget_1a28553628e9f78524e5ccfc953f51e7e8) | 
`public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::unrealized > `[`Unrealized`](#class_ph_widgets_1_1_widget_1ae4ca4ac33bb23e81372eb8df5b5664c6) | 
`public  `[`Widget`](#class_ph_widgets_1_1_widget_1a43b01493754c8a4e482633082032ba72)`(int abn)` | 
`public  `[`Widget`](#class_ph_widgets_1_1_widget_1aa2596e8b40807a3212f3ef2bf618b786)`(PtWidget_t * wdg)` | 
`public  `[`Widget`](#class_ph_widgets_1_1_widget_1a9c5dc418090a6a6b09073e272029392c)`(const `[`Widget`](#class_ph_widgets_1_1_widget)` & rhs)` | 
`public `[`Widget`](#class_ph_widgets_1_1_widget)` & `[`operator=`](#class_ph_widgets_1_1_widget_1a3756ca0fe326ce49b40242c433a495f6)`(const `[`Widget`](#class_ph_widgets_1_1_widget)` & rhs)` | 
`public bool `[`operator==`](#class_ph_widgets_1_1_widget_1a5349b7bcb1b79eb798e7def513d2c2e0)`(const `[`Widget`](#class_ph_widgets_1_1_widget)` & rhs)` | 
`public bool `[`operator<`](#class_ph_widgets_1_1_widget_1aaa283f008cfb1cace5391236c6617299)`(const `[`Widget`](#class_ph_widgets_1_1_widget)` & rhs)` | 
`public  `[`operator PtWidget_t *`](#class_ph_widgets_1_1_widget_1aaa78cad4c79ece87eb88ee58a209a340)`()` | 
`public  `[`operator const PtWidget_t *`](#class_ph_widgets_1_1_widget_1a4fedf80c9f4995982259ed525b83f5e3)`() const` | 
`public void `[`OnDestroyed`](#class_ph_widgets_1_1_widget_1afda637741bef1d4f40ca1eefc1f865e2)`(PtCallbackInfo_t * info)` | 
`public void `[`OnBlocked`](#class_ph_widgets_1_1_widget_1ad84f0eba60dbd0ef832a969b4d1f88d7)`(PtCallbackInfo_t * info)` | 
`public void `[`OnDragDrop`](#class_ph_widgets_1_1_widget_1af219024e7051b70124dabd803c314e74)`(PtCallbackInfo_t * info)` | 
`public void `[`OnOutbound`](#class_ph_widgets_1_1_widget_1abab71e8a429f00389f2bc32f505536d7)`(PtCallbackInfo_t * info)` | 
`public void `[`OnRealized`](#class_ph_widgets_1_1_widget_1aae10b1403f0e38edc4ffbee3ad462695)`(PtCallbackInfo_t * info)` | 
`public void `[`OnUnrealized`](#class_ph_widgets_1_1_widget_1a93f0ecee0849c98fc25b367da2a8e209)`(PtCallbackInfo_t * info)` | 
`protected virtual PtWidget_t * `[`widget`](#class_ph_widgets_1_1_widget_1aa6a6dc206f059b7c860583b24bf6aa7e)`() const` | 
`protected virtual void `[`check`](#class_ph_widgets_1_1_widget_1a40680c5d87133fcd2e8f136a5c32bbf0)`()` | 
`protected void `[`setEnabled`](#class_ph_widgets_1_1_widget_1a17efe14cc51e85fa2c5fd272b687c0e7)`(bool)` | 
`protected bool `[`getEnabled`](#class_ph_widgets_1_1_widget_1aa326ac75ac2805446722caf50c05a8cf)`() const` | 
`protected void `[`setWidth`](#class_ph_widgets_1_1_widget_1a5e015124ee8cb4c467969ee8c141ba04)`(unsigned short)` | 
`protected unsigned short `[`getWidth`](#class_ph_widgets_1_1_widget_1aa98e31354025b028f39367391977d546)`() const` | 
`protected void `[`setHeight`](#class_ph_widgets_1_1_widget_1ac8b6e1dd3819f45bb4bf667f13622f57)`(unsigned short)` | 
`protected unsigned short `[`getHeight`](#class_ph_widgets_1_1_widget_1acf63dabe168897041c477202fe5a3f9a)`() const` | 
`protected void `[`setDim`](#class_ph_widgets_1_1_widget_1aee5c18225ff59a252483b48d38a08add)`(PhDim_t)` | 
`protected PhDim_t `[`getDim`](#class_ph_widgets_1_1_widget_1a4a288fb17443c8628e27f4d290228ef7)`() const` | 
`protected void `[`setBevelWidth`](#class_ph_widgets_1_1_widget_1ab21a0521194e5b761e3c4d330e00014d)`(unsigned short)` | 
`protected unsigned short `[`getBevelWidth`](#class_ph_widgets_1_1_widget_1abc767cef4e0d44e2fa4f5379c3a04cec)`() const` | 
`protected void `[`setHelpTopic`](#class_ph_widgets_1_1_widget_1a4c07e7e5aad947d8d2b18021b7db98f1)`(std::string)` | 
`protected std::string `[`getHelpTopic`](#class_ph_widgets_1_1_widget_1a5de7f9de13258ad3b7657b5726feff4a)`() const` | 
`protected void `[`setLocation`](#class_ph_widgets_1_1_widget_1ada0a2edd9b1e11bcceadd3c64a962128)`(PhPoint_t)` | 
`protected PhPoint_t `[`getLocation`](#class_ph_widgets_1_1_widget_1a5f6e44b035f07d2fc2c4bc70cc374768)`() const` | 
`protected void `[`onEvent`](#class_ph_widgets_1_1_widget_1a635418d7c4890a5692c1d17cb5f321e9)`(PtCallbackList_t * cl,PtCallbackInfo_t * info)` | 

## Members

#### `public WidgetResourcesSingleton `[`resource`](#class_ph_widgets_1_1_widget_1a7864754d3f767d782c6aa886da5c10cc) {#class_ph_widgets_1_1_widget_1a7864754d3f767d782c6aa886da5c10cc}

#### `public `[`property](#classcppproperties_1_1property)< bool >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getEnabled, &Widget::setEnabled > `[`Enabled`](#class_ph_widgets_1_1_widget_1ad3ba726040db0ff4cffcda905192f250) {#class_ph_widgets_1_1_widget_1ad3ba726040db0ff4cffcda905192f250}

#### `public `[`property](#classcppproperties_1_1property)< unsigned short >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getWidth, &Widget::setWidth > `[`Width`](#class_ph_widgets_1_1_widget_1ae1f15dbfc66b76829d9986a68e71e239) {#class_ph_widgets_1_1_widget_1ae1f15dbfc66b76829d9986a68e71e239}

#### `public `[`property](#classcppproperties_1_1property)< unsigned short >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getHeight, &Widget::setHeight > `[`Height`](#class_ph_widgets_1_1_widget_1aadd439332d7bac78db72287526ba05cd) {#class_ph_widgets_1_1_widget_1aadd439332d7bac78db72287526ba05cd}

#### `public `[`property](#classcppproperties_1_1property)< PhDim_t >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getDim, &Widget::setDim > `[`Size`](#class_ph_widgets_1_1_widget_1a6e49f60ffe948037c92f5e8ba97ab4f5) {#class_ph_widgets_1_1_widget_1a6e49f60ffe948037c92f5e8ba97ab4f5}

#### `public `[`property](#classcppproperties_1_1property)< unsigned short >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getBevelWidth, &Widget::setBevelWidth > `[`BevelWidth`](#class_ph_widgets_1_1_widget_1aae526ae783a73b2809e0ca1eb2fb456e) {#class_ph_widgets_1_1_widget_1aae526ae783a73b2809e0ca1eb2fb456e}

#### `public `[`property](#classcppproperties_1_1property)< std::string >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getHelpTopic, &Widget::setHelpTopic > `[`HelpTopic`](#class_ph_widgets_1_1_widget_1a410640fc73b0aa7d8343bf13cbbb2e1f) {#class_ph_widgets_1_1_widget_1a410640fc73b0aa7d8343bf13cbbb2e1f}

#### `public `[`property](#classcppproperties_1_1property)< PhPoint_t >::bind< [Widget`](#class_ph_widgets_1_1_widget)`, &Widget::getLocation, &Widget::setLocation > `[`Location`](#class_ph_widgets_1_1_widget_1a185eb01b846e20c7ba986da2e0663ee8) {#class_ph_widgets_1_1_widget_1a185eb01b846e20c7ba986da2e0663ee8}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::destroyed > `[`Destroyed`](#class_ph_widgets_1_1_widget_1af1e24b7efd98f6395b2b9013027777c0) {#class_ph_widgets_1_1_widget_1af1e24b7efd98f6395b2b9013027777c0}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::blocked > `[`Blocked`](#class_ph_widgets_1_1_widget_1abc5594d08c6e0ab9da8a8962caddc665) {#class_ph_widgets_1_1_widget_1abc5594d08c6e0ab9da8a8962caddc665}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::dnd > `[`DragDrop`](#class_ph_widgets_1_1_widget_1a045ced187e442b6d9d7ca37412055ec9) {#class_ph_widgets_1_1_widget_1a045ced187e442b6d9d7ca37412055ec9}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::is_destroyed > `[`IsDestroyed`](#class_ph_widgets_1_1_widget_1a035653a11b43dc468898fdcca8c179de) {#class_ph_widgets_1_1_widget_1a035653a11b43dc468898fdcca8c179de}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::outbound > `[`Outbound`](#class_ph_widgets_1_1_widget_1a59e2041a2aa676a17182766438ab67a3) {#class_ph_widgets_1_1_widget_1a59e2041a2aa676a17182766438ab67a3}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::realized > `[`Realized`](#class_ph_widgets_1_1_widget_1a28553628e9f78524e5ccfc953f51e7e8) {#class_ph_widgets_1_1_widget_1a28553628e9f78524e5ccfc953f51e7e8}

#### `public `[`phwidgets_event](#class_ph_widgets_1_1_widget_1_1phwidgets__event)< [Widget`](#class_ph_widgets_1_1_widget)`, Widget::Callbacks::unrealized > `[`Unrealized`](#class_ph_widgets_1_1_widget_1ae4ca4ac33bb23e81372eb8df5b5664c6) {#class_ph_widgets_1_1_widget_1ae4ca4ac33bb23e81372eb8df5b5664c6}

#### `public  `[`Widget`](#class_ph_widgets_1_1_widget_1a43b01493754c8a4e482633082032ba72)`(int abn)` {#class_ph_widgets_1_1_widget_1a43b01493754c8a4e482633082032ba72}

#### `public  `[`Widget`](#class_ph_widgets_1_1_widget_1aa2596e8b40807a3212f3ef2bf618b786)`(PtWidget_t * wdg)` {#class_ph_widgets_1_1_widget_1aa2596e8b40807a3212f3ef2bf618b786}

#### `public  `[`Widget`](#class_ph_widgets_1_1_widget_1a9c5dc418090a6a6b09073e272029392c)`(const `[`Widget`](#class_ph_widgets_1_1_widget)` & rhs)` {#class_ph_widgets_1_1_widget_1a9c5dc418090a6a6b09073e272029392c}

#### `public `[`Widget`](#class_ph_widgets_1_1_widget)` & `[`operator=`](#class_ph_widgets_1_1_widget_1a3756ca0fe326ce49b40242c433a495f6)`(const `[`Widget`](#class_ph_widgets_1_1_widget)` & rhs)` {#class_ph_widgets_1_1_widget_1a3756ca0fe326ce49b40242c433a495f6}

#### `public bool `[`operator==`](#class_ph_widgets_1_1_widget_1a5349b7bcb1b79eb798e7def513d2c2e0)`(const `[`Widget`](#class_ph_widgets_1_1_widget)` & rhs)` {#class_ph_widgets_1_1_widget_1a5349b7bcb1b79eb798e7def513d2c2e0}

#### `public bool `[`operator<`](#class_ph_widgets_1_1_widget_1aaa283f008cfb1cace5391236c6617299)`(const `[`Widget`](#class_ph_widgets_1_1_widget)` & rhs)` {#class_ph_widgets_1_1_widget_1aaa283f008cfb1cace5391236c6617299}

#### `public  `[`operator PtWidget_t *`](#class_ph_widgets_1_1_widget_1aaa78cad4c79ece87eb88ee58a209a340)`()` {#class_ph_widgets_1_1_widget_1aaa78cad4c79ece87eb88ee58a209a340}

#### `public  `[`operator const PtWidget_t *`](#class_ph_widgets_1_1_widget_1a4fedf80c9f4995982259ed525b83f5e3)`() const` {#class_ph_widgets_1_1_widget_1a4fedf80c9f4995982259ed525b83f5e3}

#### `public void `[`OnDestroyed`](#class_ph_widgets_1_1_widget_1afda637741bef1d4f40ca1eefc1f865e2)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_widget_1afda637741bef1d4f40ca1eefc1f865e2}

#### `public void `[`OnBlocked`](#class_ph_widgets_1_1_widget_1ad84f0eba60dbd0ef832a969b4d1f88d7)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_widget_1ad84f0eba60dbd0ef832a969b4d1f88d7}

#### `public void `[`OnDragDrop`](#class_ph_widgets_1_1_widget_1af219024e7051b70124dabd803c314e74)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_widget_1af219024e7051b70124dabd803c314e74}

#### `public void `[`OnOutbound`](#class_ph_widgets_1_1_widget_1abab71e8a429f00389f2bc32f505536d7)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_widget_1abab71e8a429f00389f2bc32f505536d7}

#### `public void `[`OnRealized`](#class_ph_widgets_1_1_widget_1aae10b1403f0e38edc4ffbee3ad462695)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_widget_1aae10b1403f0e38edc4ffbee3ad462695}

#### `public void `[`OnUnrealized`](#class_ph_widgets_1_1_widget_1a93f0ecee0849c98fc25b367da2a8e209)`(PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_widget_1a93f0ecee0849c98fc25b367da2a8e209}

#### `protected virtual PtWidget_t * `[`widget`](#class_ph_widgets_1_1_widget_1aa6a6dc206f059b7c860583b24bf6aa7e)`() const` {#class_ph_widgets_1_1_widget_1aa6a6dc206f059b7c860583b24bf6aa7e}

#### `protected virtual void `[`check`](#class_ph_widgets_1_1_widget_1a40680c5d87133fcd2e8f136a5c32bbf0)`()` {#class_ph_widgets_1_1_widget_1a40680c5d87133fcd2e8f136a5c32bbf0}

#### `protected void `[`setEnabled`](#class_ph_widgets_1_1_widget_1a17efe14cc51e85fa2c5fd272b687c0e7)`(bool)` {#class_ph_widgets_1_1_widget_1a17efe14cc51e85fa2c5fd272b687c0e7}

#### `protected bool `[`getEnabled`](#class_ph_widgets_1_1_widget_1aa326ac75ac2805446722caf50c05a8cf)`() const` {#class_ph_widgets_1_1_widget_1aa326ac75ac2805446722caf50c05a8cf}

#### `protected void `[`setWidth`](#class_ph_widgets_1_1_widget_1a5e015124ee8cb4c467969ee8c141ba04)`(unsigned short)` {#class_ph_widgets_1_1_widget_1a5e015124ee8cb4c467969ee8c141ba04}

#### `protected unsigned short `[`getWidth`](#class_ph_widgets_1_1_widget_1aa98e31354025b028f39367391977d546)`() const` {#class_ph_widgets_1_1_widget_1aa98e31354025b028f39367391977d546}

#### `protected void `[`setHeight`](#class_ph_widgets_1_1_widget_1ac8b6e1dd3819f45bb4bf667f13622f57)`(unsigned short)` {#class_ph_widgets_1_1_widget_1ac8b6e1dd3819f45bb4bf667f13622f57}

#### `protected unsigned short `[`getHeight`](#class_ph_widgets_1_1_widget_1acf63dabe168897041c477202fe5a3f9a)`() const` {#class_ph_widgets_1_1_widget_1acf63dabe168897041c477202fe5a3f9a}

#### `protected void `[`setDim`](#class_ph_widgets_1_1_widget_1aee5c18225ff59a252483b48d38a08add)`(PhDim_t)` {#class_ph_widgets_1_1_widget_1aee5c18225ff59a252483b48d38a08add}

#### `protected PhDim_t `[`getDim`](#class_ph_widgets_1_1_widget_1a4a288fb17443c8628e27f4d290228ef7)`() const` {#class_ph_widgets_1_1_widget_1a4a288fb17443c8628e27f4d290228ef7}

#### `protected void `[`setBevelWidth`](#class_ph_widgets_1_1_widget_1ab21a0521194e5b761e3c4d330e00014d)`(unsigned short)` {#class_ph_widgets_1_1_widget_1ab21a0521194e5b761e3c4d330e00014d}

#### `protected unsigned short `[`getBevelWidth`](#class_ph_widgets_1_1_widget_1abc767cef4e0d44e2fa4f5379c3a04cec)`() const` {#class_ph_widgets_1_1_widget_1abc767cef4e0d44e2fa4f5379c3a04cec}

#### `protected void `[`setHelpTopic`](#class_ph_widgets_1_1_widget_1a4c07e7e5aad947d8d2b18021b7db98f1)`(std::string)` {#class_ph_widgets_1_1_widget_1a4c07e7e5aad947d8d2b18021b7db98f1}

#### `protected std::string `[`getHelpTopic`](#class_ph_widgets_1_1_widget_1a5de7f9de13258ad3b7657b5726feff4a)`() const` {#class_ph_widgets_1_1_widget_1a5de7f9de13258ad3b7657b5726feff4a}

#### `protected void `[`setLocation`](#class_ph_widgets_1_1_widget_1ada0a2edd9b1e11bcceadd3c64a962128)`(PhPoint_t)` {#class_ph_widgets_1_1_widget_1ada0a2edd9b1e11bcceadd3c64a962128}

#### `protected PhPoint_t `[`getLocation`](#class_ph_widgets_1_1_widget_1a5f6e44b035f07d2fc2c4bc70cc374768)`() const` {#class_ph_widgets_1_1_widget_1a5f6e44b035f07d2fc2c4bc70cc374768}

#### `protected void `[`onEvent`](#class_ph_widgets_1_1_widget_1a635418d7c4890a5692c1d17cb5f321e9)`(PtCallbackList_t * cl,PtCallbackInfo_t * info)` {#class_ph_widgets_1_1_widget_1a635418d7c4890a5692c1d17cb5f321e9}

# struct `PhWidgets::Events` {#struct_ph_widgets_1_1_events}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Hotkeys` {#struct_ph_widgets_1_1_hotkeys}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::KeyModes` {#struct_ph_widgets_1_1_key_modes}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::ResourceFrom` {#struct_ph_widgets_1_1_resource_from}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::WidgetResourceGroupType` {#struct_ph_widgets_1_1_widget_resource_group_type}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `PhWidgets::detail` {#namespace_ph_widgets_1_1detail}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`PhWidgets::detail::IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget) | 
`class `[`PhWidgets::detail::NotImplemented`](#class_ph_widgets_1_1detail_1_1_not_implemented) | 
`class `[`PhWidgets::detail::WidgetResourceBase`](#class_ph_widgets_1_1detail_1_1_widget_resource_base) | 
`struct `[`PhWidgets::detail::WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::alloc_type, const void * >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::alloc_type, void >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::array_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_fa2e5b40e88a486be9e9f3585ccf3ef7) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::boolean_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_af5f72a317eac477cdf62ef098d16510) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::color_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::color_type, void >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::complex_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_b482aae34046e372616d439d37c558b2) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::flag_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::function_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_adbcbfb8d8b03d47197e792d88a26faf) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::image_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e20d9905b62d081e81deba90953fed5a) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::pointer_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_7a89236ea0bae1efae19bae0c2f87339) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::scalar_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::string_type, const char * >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::string_type, void >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd) | 
`struct `[`PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::struct_type, ResourceT >`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8) | 
`struct `[`PhWidgets::detail::WidgetArgumentsBase`](#struct_ph_widgets_1_1detail_1_1_widget_arguments_base) | 
`struct `[`PhWidgets::detail::WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback) | 
`struct `[`PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::callback_type, PtCallback_t * >`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37) | 
`struct `[`PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::callback_type, void >`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751) | 
`struct `[`PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::hotkey_type, PtHotkeyCallback_t * >`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc) | 
`struct `[`PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::hotkey_type, void >`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04) | 
`struct `[`PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::raw_type, PtRawCallback_t * >`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055) | 
`struct `[`PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::raw_type, void >`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b) | 
`struct `[`PhWidgets::detail::WidgetCallbacksBase`](#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base) | 

# class `PhWidgets::detail::IPtWidget` {#class_ph_widgets_1_1detail_1_1_i_pt_widget}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public PtWidget_t * `[`widget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget_1a5c2194c9300ff29cf830b91601bb4905)`() const` | 

## Members

#### `public PtWidget_t * `[`widget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget_1a5c2194c9300ff29cf830b91601bb4905)`() const` {#class_ph_widgets_1_1detail_1_1_i_pt_widget_1a5c2194c9300ff29cf830b91601bb4905}

# class `PhWidgets::detail::NotImplemented` {#class_ph_widgets_1_1detail_1_1_not_implemented}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# class `PhWidgets::detail::WidgetResourceBase` {#class_ph_widgets_1_1detail_1_1_widget_resource_base}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`~WidgetResourceBase`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a2e258b47615e316fea2afba2d2c17b09)`()` | 
`protected ArgT `[`_arg`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1aa61b36a8bf5ef73cb8264f4c46a88784) | 
`protected `[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * `[`_rwidget`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ab62fe22e3e429c4ee1b3fecf332e1b7f) | 
`protected inline  `[`WidgetResourceBase`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ae220f26bcd52b551b8870a97d20cb8a7)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`protected inline int `[`setScalar`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a05e6a2a8c9335b5bce267f17276ff4ab)`(const void * scval)` | 
`protected inline int `[`setColor`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1af5ac34d4a7b525b8d5cf2841e1762983)`(PgColor_t color)` | 
`protected inline int `[`setString`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ad5f0c50847ebb4c5eab32f0815cd7a99)`(const char * str)` | 
`protected inline int `[`setAlloc`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a5dbeb568dbfa503429af7b78a45a9437)`(const void ** pdata,size_t size)` | 
`protected inline int `[`setImage`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a7d94a11ff17850904f574f728dec214d)`(const void ** pimage)` | 
`protected template<typename T,size_t count>`  <br/>`inline int `[`setArray`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ae16238f7d1ba8b1f70e7a42e21249a92)`(T(&) arr)` | 
`protected inline int `[`setArray`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1afa2e0bd53786b26759f825b3cc5f4868)`(const void * parr,size_t count)` | 
`protected inline int `[`setFlag`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a45eaeb54c78ff7538c7e9218dde5c0bc)`(long flag,long bits)` | 
`protected inline int `[`setFlag`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a12adeea2324c53689bf17da3e1929194)`(long flag,bool on)` | 
`protected inline int `[`setPointer`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a37b5a08bd7044c0278de0a7d8c6d2633)`(const void * p)` | 
`protected inline int `[`setStruct`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a9e93ae08c288365694d6982baa9e4f2f)`(const void * pdata)` | 
`protected inline int `[`setBoolean`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ade501587743de0acca31fe8db2744395)`(bool val)` | 
`protected template<size_t count>`  <br/>`inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ab9aa14b94ef7ef99ae2a2b9317be82f3)`(PtCallback_t const (&) callbacks)` | 
`protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ade2f5a2a1be7f0a6864f4c2cb901ea6f)`(PtCallback_t callback)` | 
`protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ab48c5ff3dc5454c5b790736846365436)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` | 
`protected template<size_t count>`  <br/>`inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1af2bb389bfca00a9858d80cd0cb3c9589)`(PtRawCallback_t const (&) callbacks)` | 
`protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1af9e19ed1bd5d295197722af0bcb02d9f)`(PtRawCallback_t callback)` | 
`protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a0a4a9bc015546c01f95e52ee5b3fa345)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` | 
`protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a7d9039fc647003f7d24bc34ab189a871)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode,bool chained,void * data)` | 
`protected template<size_t count>`  <br/>`inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a29975e20ba1368c0742b50a60502abb9)`(PtCallback_t const (&) callbacks)` | 
`protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a6b0fb4d1ef3c5157998d8282a6e3c4d2)`(PtCallback_t callback)` | 
`protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a3176291991ef576f2a4910fa8d8a6dea)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` | 
`protected template<size_t count>`  <br/>`inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a31c53497023c1383a632a46f244972c7)`(PtRawCallback_t const (&) callbacks)` | 
`protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a923714067bbc22b9c35dd284031ddea0)`(PtRawCallback_t callback)` | 
`protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a4ec0a2c33394a94fb9a8e82a3756d8af)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` | 
`protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1adb247e9b9a19f1d29679876e32b70649)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode,bool chained,void * data)` | 
`protected template<typename T>`  <br/>`inline T `[`getScalar`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a9d0f06f12f9354b149db46dc8e4188d5)`() const` | 
`protected template<typename T>`  <br/>`inline T `[`getString`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a33fbf70c3a3b3b7c1724017e3285eda1)`() const` | 
`protected inline bool `[`getBoolean`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1aa2526ea68ff872c8204a03dedfee217d)`() const` | 
`protected template<typename T>`  <br/>`inline T * `[`getStruct`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a404a5434f9156aa97845490d721bb0ab)`() const` | 
`protected template<typename T>`  <br/>`inline T * `[`getAlloc`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1aa7c231f166447792bfe5063c5157765d)`() const` | 
`protected inline PtCallbackList_t * `[`getLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a14a174c543c40d974b6362389c43ed94)`() const` | 

## Members

#### `public inline  `[`~WidgetResourceBase`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a2e258b47615e316fea2afba2d2c17b09)`()` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a2e258b47615e316fea2afba2d2c17b09}

#### `protected ArgT `[`_arg`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1aa61b36a8bf5ef73cb8264f4c46a88784) {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1aa61b36a8bf5ef73cb8264f4c46a88784}

#### `protected `[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * `[`_rwidget`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ab62fe22e3e429c4ee1b3fecf332e1b7f) {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ab62fe22e3e429c4ee1b3fecf332e1b7f}

#### `protected inline  `[`WidgetResourceBase`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ae220f26bcd52b551b8870a97d20cb8a7)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ae220f26bcd52b551b8870a97d20cb8a7}

#### `protected inline int `[`setScalar`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a05e6a2a8c9335b5bce267f17276ff4ab)`(const void * scval)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a05e6a2a8c9335b5bce267f17276ff4ab}

#### `protected inline int `[`setColor`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1af5ac34d4a7b525b8d5cf2841e1762983)`(PgColor_t color)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1af5ac34d4a7b525b8d5cf2841e1762983}

#### `protected inline int `[`setString`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ad5f0c50847ebb4c5eab32f0815cd7a99)`(const char * str)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ad5f0c50847ebb4c5eab32f0815cd7a99}

#### `protected inline int `[`setAlloc`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a5dbeb568dbfa503429af7b78a45a9437)`(const void ** pdata,size_t size)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a5dbeb568dbfa503429af7b78a45a9437}

#### `protected inline int `[`setImage`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a7d94a11ff17850904f574f728dec214d)`(const void ** pimage)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a7d94a11ff17850904f574f728dec214d}

#### `protected template<typename T,size_t count>`  <br/>`inline int `[`setArray`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ae16238f7d1ba8b1f70e7a42e21249a92)`(T(&) arr)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ae16238f7d1ba8b1f70e7a42e21249a92}

#### `protected inline int `[`setArray`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1afa2e0bd53786b26759f825b3cc5f4868)`(const void * parr,size_t count)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1afa2e0bd53786b26759f825b3cc5f4868}

#### `protected inline int `[`setFlag`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a45eaeb54c78ff7538c7e9218dde5c0bc)`(long flag,long bits)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a45eaeb54c78ff7538c7e9218dde5c0bc}

#### `protected inline int `[`setFlag`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a12adeea2324c53689bf17da3e1929194)`(long flag,bool on)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a12adeea2324c53689bf17da3e1929194}

#### `protected inline int `[`setPointer`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a37b5a08bd7044c0278de0a7d8c6d2633)`(const void * p)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a37b5a08bd7044c0278de0a7d8c6d2633}

#### `protected inline int `[`setStruct`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a9e93ae08c288365694d6982baa9e4f2f)`(const void * pdata)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a9e93ae08c288365694d6982baa9e4f2f}

#### `protected inline int `[`setBoolean`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ade501587743de0acca31fe8db2744395)`(bool val)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ade501587743de0acca31fe8db2744395}

#### `protected template<size_t count>`  <br/>`inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ab9aa14b94ef7ef99ae2a2b9317be82f3)`(PtCallback_t const (&) callbacks)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ab9aa14b94ef7ef99ae2a2b9317be82f3}

#### `protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ade2f5a2a1be7f0a6864f4c2cb901ea6f)`(PtCallback_t callback)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ade2f5a2a1be7f0a6864f4c2cb901ea6f}

#### `protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ab48c5ff3dc5454c5b790736846365436)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1ab48c5ff3dc5454c5b790736846365436}

#### `protected template<size_t count>`  <br/>`inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1af2bb389bfca00a9858d80cd0cb3c9589)`(PtRawCallback_t const (&) callbacks)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1af2bb389bfca00a9858d80cd0cb3c9589}

#### `protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1af9e19ed1bd5d295197722af0bcb02d9f)`(PtRawCallback_t callback)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1af9e19ed1bd5d295197722af0bcb02d9f}

#### `protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a0a4a9bc015546c01f95e52ee5b3fa345)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a0a4a9bc015546c01f95e52ee5b3fa345}

#### `protected inline void `[`addLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a7d9039fc647003f7d24bc34ab189a871)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode,bool chained,void * data)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a7d9039fc647003f7d24bc34ab189a871}

#### `protected template<size_t count>`  <br/>`inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a29975e20ba1368c0742b50a60502abb9)`(PtCallback_t const (&) callbacks)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a29975e20ba1368c0742b50a60502abb9}

#### `protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a6b0fb4d1ef3c5157998d8282a6e3c4d2)`(PtCallback_t callback)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a6b0fb4d1ef3c5157998d8282a6e3c4d2}

#### `protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a3176291991ef576f2a4910fa8d8a6dea)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a3176291991ef576f2a4910fa8d8a6dea}

#### `protected template<size_t count>`  <br/>`inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a31c53497023c1383a632a46f244972c7)`(PtRawCallback_t const (&) callbacks)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a31c53497023c1383a632a46f244972c7}

#### `protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a923714067bbc22b9c35dd284031ddea0)`(PtRawCallback_t callback)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a923714067bbc22b9c35dd284031ddea0}

#### `protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a4ec0a2c33394a94fb9a8e82a3756d8af)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a4ec0a2c33394a94fb9a8e82a3756d8af}

#### `protected inline void `[`removeLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1adb247e9b9a19f1d29679876e32b70649)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode,bool chained,void * data)` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1adb247e9b9a19f1d29679876e32b70649}

#### `protected template<typename T>`  <br/>`inline T `[`getScalar`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a9d0f06f12f9354b149db46dc8e4188d5)`() const` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a9d0f06f12f9354b149db46dc8e4188d5}

#### `protected template<typename T>`  <br/>`inline T `[`getString`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a33fbf70c3a3b3b7c1724017e3285eda1)`() const` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a33fbf70c3a3b3b7c1724017e3285eda1}

#### `protected inline bool `[`getBoolean`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1aa2526ea68ff872c8204a03dedfee217d)`() const` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1aa2526ea68ff872c8204a03dedfee217d}

#### `protected template<typename T>`  <br/>`inline T * `[`getStruct`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a404a5434f9156aa97845490d721bb0ab)`() const` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a404a5434f9156aa97845490d721bb0ab}

#### `protected template<typename T>`  <br/>`inline T * `[`getAlloc`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1aa7c231f166447792bfe5063c5157765d)`() const` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1aa7c231f166447792bfe5063c5157765d}

#### `protected inline PtCallbackList_t * `[`getLink`](#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a14a174c543c40d974b6362389c43ed94)`() const` {#class_ph_widgets_1_1detail_1_1_widget_resource_base_1a14a174c543c40d974b6362389c43ed94}

# struct `PhWidgets::detail::WidgetArgument` {#struct_ph_widgets_1_1detail_1_1_widget_argument}

```
struct PhWidgets::detail::WidgetArgument
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::alloc_type, const void * >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::alloc_type, const void * >
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1aedc76c9df579d251a4503ebc650b2021)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1a5bedd9e1cb622f911e50f2af59ae7d1d)`()` | 
`public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1a143990eba40bf040f31abe6be1b7c362)`(const void * pdata,size_t size)` | 
`public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1ab5be268842c71070b9f1227c6821d890)`(const void * pdata)` | 
`public inline const void * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1a557e43279ea84ded7ab4114ef5f58ca6)`() const` | 

## Members

#### `public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1aedc76c9df579d251a4503ebc650b2021)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1aedc76c9df579d251a4503ebc650b2021}

#### `public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1a5bedd9e1cb622f911e50f2af59ae7d1d)`()` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1a5bedd9e1cb622f911e50f2af59ae7d1d}

#### `public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1a143990eba40bf040f31abe6be1b7c362)`(const void * pdata,size_t size)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1a143990eba40bf040f31abe6be1b7c362}

#### `public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1ab5be268842c71070b9f1227c6821d890)`(const void * pdata)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1ab5be268842c71070b9f1227c6821d890}

#### `public inline const void * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1a557e43279ea84ded7ab4114ef5f58ca6)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_39c58aa89427d15b16ff56b24b470e39_1a557e43279ea84ded7ab4114ef5f58ca6}

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::alloc_type, void >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::alloc_type, void >
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1a5750196a3d95dba1fe89c780a5577d30)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1aa3a0f54b9c69ff3717773d792ba60ab1)`()` | 
`public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1a575955dd5d176eb1e94171d66c98579f)`(const void * pdata,size_t size)` | 
`public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1a1bfd5e1bc6f4db04384bddfe1df669c0)`(const void * pdata)` | 
`public inline const void * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1aa80cd977a93f673985bece9147d988a1)`() const` | 

## Members

#### `public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1a5750196a3d95dba1fe89c780a5577d30)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1a5750196a3d95dba1fe89c780a5577d30}

#### `public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1aa3a0f54b9c69ff3717773d792ba60ab1)`()` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1aa3a0f54b9c69ff3717773d792ba60ab1}

#### `public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1a575955dd5d176eb1e94171d66c98579f)`(const void * pdata,size_t size)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1a575955dd5d176eb1e94171d66c98579f}

#### `public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1a1bfd5e1bc6f4db04384bddfe1df669c0)`(const void * pdata)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1a1bfd5e1bc6f4db04384bddfe1df669c0}

#### `public inline const void * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1aa80cd977a93f673985bece9147d988a1)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_96680b91f90adbe9fb7b035584c91542_1aa80cd977a93f673985bece9147d988a1}

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::array_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_fa2e5b40e88a486be9e9f3585ccf3ef7}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::array_type, ResourceT >
  : private PhWidgets::detail::NotImplemented
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::boolean_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_af5f72a317eac477cdf62ef098d16510}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::boolean_type, ResourceT >
  : private PhWidgets::detail::NotImplemented
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::color_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::color_type, ResourceT >
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1a7c6f7d688341c166bd9234b50426bf8b)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1a2047107189818e3d616245a4067f421e)`()` | 
`public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1a836c37c1b6785467bbd20f6c86fee4e6)`(resource_type color)` | 
`public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1af77b8a5fb9a060b74ee5dbf6f9f435bd)`() const` | 

## Members

#### `public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1a7c6f7d688341c166bd9234b50426bf8b)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1a7c6f7d688341c166bd9234b50426bf8b}

#### `public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1a2047107189818e3d616245a4067f421e)`()` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1a2047107189818e3d616245a4067f421e}

#### `public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1a836c37c1b6785467bbd20f6c86fee4e6)`(resource_type color)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1a836c37c1b6785467bbd20f6c86fee4e6}

#### `public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1af77b8a5fb9a060b74ee5dbf6f9f435bd)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_51fd9aa1ed0a9ae9a16c104238063413_1af77b8a5fb9a060b74ee5dbf6f9f435bd}

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::color_type, void >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::color_type, void >
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1a0c01bd773388d8266a5a3d0b372fbdea)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1ab4dca8409e0c37d69983a5a5af83dbfb)`()` | 
`public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1a5523a90628b80ce9c5ed1a08ba2165e2)`(resource_type color)` | 
`public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1ae68a83241c2c9b0bad1f9c96d81bee11)`() const` | 

## Members

#### `public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1a0c01bd773388d8266a5a3d0b372fbdea)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1a0c01bd773388d8266a5a3d0b372fbdea}

#### `public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1ab4dca8409e0c37d69983a5a5af83dbfb)`()` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1ab4dca8409e0c37d69983a5a5af83dbfb}

#### `public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1a5523a90628b80ce9c5ed1a08ba2165e2)`(resource_type color)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1a5523a90628b80ce9c5ed1a08ba2165e2}

#### `public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1ae68a83241c2c9b0bad1f9c96d81bee11)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3d695d9ea7cf46c9f1c7ad6a7017d30b_1ae68a83241c2c9b0bad1f9c96d81bee11}

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::complex_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_b482aae34046e372616d439d37c558b2}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::complex_type, ResourceT >
  : private PhWidgets::detail::NotImplemented
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::flag_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::flag_type, ResourceT >
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1a1e3aabf59b2d455da183e7d856cf4af3)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1ac7654c78052bc42a37793bfe457a837c)`()` | 
`public template<typename A1,typename A2>`  <br/>`inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1ab52cbd3e04676fea577744d7cfe58c32)`(A1 flag,A2 mask)` | 
`public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1a47c81fcda5002813956dd6bfc4797500)`() const` | 
`public template<typename A1>`  <br/>`inline bool `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1a5a520ac28865b3b494548d0656ad9583)`(A1 flag) const` | 

## Members

#### `public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1a1e3aabf59b2d455da183e7d856cf4af3)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1a1e3aabf59b2d455da183e7d856cf4af3}

#### `public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1ac7654c78052bc42a37793bfe457a837c)`()` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1ac7654c78052bc42a37793bfe457a837c}

#### `public template<typename A1,typename A2>`  <br/>`inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1ab52cbd3e04676fea577744d7cfe58c32)`(A1 flag,A2 mask)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1ab52cbd3e04676fea577744d7cfe58c32}

#### `public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1a47c81fcda5002813956dd6bfc4797500)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1a47c81fcda5002813956dd6bfc4797500}

#### `public template<typename A1>`  <br/>`inline bool `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1a5a520ac28865b3b494548d0656ad9583)`(A1 flag) const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_019ceba6ac52d1f2d858a60e422e8bf1_1a5a520ac28865b3b494548d0656ad9583}

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::function_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_adbcbfb8d8b03d47197e792d88a26faf}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::function_type, ResourceT >
  : private PhWidgets::detail::NotImplemented
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::image_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e20d9905b62d081e81deba90953fed5a}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::image_type, ResourceT >
  : private PhWidgets::detail::NotImplemented
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::pointer_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_7a89236ea0bae1efae19bae0c2f87339}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::pointer_type, ResourceT >
  : private PhWidgets::detail::NotImplemented
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::scalar_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::scalar_type, ResourceT >
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a3c7430bb08be2834c2b8746bc9360e30)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a22c44f1afe8d801cc6774e3f9d7be357)`()` | 
`public template<typename T>`  <br/>`inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a7db110a299c9c011fdc306e1006a12e2)`(T value)` | 
`public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a970cc1caee13a767d6aa66cce145e956)`() const` | 

## Members

#### `public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a3c7430bb08be2834c2b8746bc9360e30)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a3c7430bb08be2834c2b8746bc9360e30}

#### `public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a22c44f1afe8d801cc6774e3f9d7be357)`()` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a22c44f1afe8d801cc6774e3f9d7be357}

#### `public template<typename T>`  <br/>`inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a7db110a299c9c011fdc306e1006a12e2)`(T value)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a7db110a299c9c011fdc306e1006a12e2}

#### `public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a970cc1caee13a767d6aa66cce145e956)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_f8db5db7f1e30fbead4d1ac1a8fa1152_1a970cc1caee13a767d6aa66cce145e956}

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::string_type, const char * >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::string_type, const char * >
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1a6f1b3089ffd0f0c5c93c491534102c43)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1af3f1c6e2fde50e015f1d6650d95c4858)`()` | 
`public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1a54127bba8fb124f5b404459d6764eb68)`(const char * str)` | 
`public inline const char * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1aeaf704d53d058b46c0654ce872bf8851)`() const` | 

## Members

#### `public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1a6f1b3089ffd0f0c5c93c491534102c43)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1a6f1b3089ffd0f0c5c93c491534102c43}

#### `public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1af3f1c6e2fde50e015f1d6650d95c4858)`()` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1af3f1c6e2fde50e015f1d6650d95c4858}

#### `public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1a54127bba8fb124f5b404459d6764eb68)`(const char * str)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1a54127bba8fb124f5b404459d6764eb68}

#### `public inline const char * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1aeaf704d53d058b46c0654ce872bf8851)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_e8129a316a0ef7204b9a8ee724c64fd9_1aeaf704d53d058b46c0654ce872bf8851}

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::string_type, void >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::string_type, void >
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1ab1e069f88e520cc789b6dfd6de4082c8)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1a28d2dd1d08177e7e8efc1639d9359ffa)`()` | 
`public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1a150087965e1c309bc5db09b5639087c8)`(const char * str)` | 
`public inline const char * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1a5b6edeca127f48cc7788120ec4c3712f)`() const` | 

## Members

#### `public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1ab1e069f88e520cc789b6dfd6de4082c8)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1ab1e069f88e520cc789b6dfd6de4082c8}

#### `public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1a28d2dd1d08177e7e8efc1639d9359ffa)`()` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1a28d2dd1d08177e7e8efc1639d9359ffa}

#### `public inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1a150087965e1c309bc5db09b5639087c8)`(const char * str)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1a150087965e1c309bc5db09b5639087c8}

#### `public inline const char * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1a5b6edeca127f48cc7788120ec4c3712f)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_55c9b8a20aacabf3cc4133e322a970fd_1a5b6edeca127f48cc7788120ec4c3712f}

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::struct_type, ResourceT >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8}

```
struct PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::struct_type, ResourceT >
  : private PhWidgets::detail::WidgetResourceBase< ArgT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a34a4bf87e5dbea102ab000c7ce10e7cf)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` | 
`public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a252f519766fba38fb98cc85501d1fdca)`()` | 
`public template<typename T>`  <br/>`inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1af4f9a51c6e33e9b3b0c5c123f9119e7a)`(const T & value)` | 
`public template<typename T>`  <br/>`inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a835e1df99061be5ccea5f81f0c09ebbf)`(T * value)` | 
`public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a1ce53d2bd19a453f257c0ff1ea8cd448)`() const` | 

## Members

#### `public inline  `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a34a4bf87e5dbea102ab000c7ce10e7cf)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,ArgT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a34a4bf87e5dbea102ab000c7ce10e7cf}

#### `public inline  `[`~WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a252f519766fba38fb98cc85501d1fdca)`()` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a252f519766fba38fb98cc85501d1fdca}

#### `public template<typename T>`  <br/>`inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1af4f9a51c6e33e9b3b0c5c123f9119e7a)`(const T & value)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1af4f9a51c6e33e9b3b0c5c123f9119e7a}

#### `public template<typename T>`  <br/>`inline int `[`set`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a835e1df99061be5ccea5f81f0c09ebbf)`(T * value)` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a835e1df99061be5ccea5f81f0c09ebbf}

#### `public inline resource_type `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a1ce53d2bd19a453f257c0ff1ea8cd448)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_9138323019af0c3ccb44cd3a36cf7af8_1a1ce53d2bd19a453f257c0ff1ea8cd448}

# struct `PhWidgets::detail::WidgetArgumentsBase` {#struct_ph_widgets_1_1detail_1_1_widget_arguments_base}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<class ArgT,class ResourceGroupT,class ResourceT>`  <br/>`inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`resource`](#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1a2407178b46e9b6b2f390654a85730df2)`(const ArgT indx) const` | 
`protected `[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * `[`_widget`](#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1ab90efec0ce0a6368b49dd902506a3246) | 
`protected inline  `[`WidgetArgumentsBase`](#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1ac636f695bb13f89489427eafe3fe9c77)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetArgumentsBase`](#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1ab7def5c42a57fd02e2be4ce3e4ebf837)`()` | 

## Members

#### `public template<class ArgT,class ResourceGroupT,class ResourceT>`  <br/>`inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`resource`](#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1a2407178b46e9b6b2f390654a85730df2)`(const ArgT indx) const` {#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1a2407178b46e9b6b2f390654a85730df2}

#### `protected `[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * `[`_widget`](#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1ab90efec0ce0a6368b49dd902506a3246) {#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1ab90efec0ce0a6368b49dd902506a3246}

#### `protected inline  `[`WidgetArgumentsBase`](#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1ac636f695bb13f89489427eafe3fe9c77)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1ac636f695bb13f89489427eafe3fe9c77}

#### `protected inline  `[`~WidgetArgumentsBase`](#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1ab7def5c42a57fd02e2be4ce3e4ebf837)`()` {#struct_ph_widgets_1_1detail_1_1_widget_arguments_base_1ab7def5c42a57fd02e2be4ce3e4ebf837}

# struct `PhWidgets::detail::WidgetCallback` {#struct_ph_widgets_1_1detail_1_1_widget_callback}

```
struct PhWidgets::detail::WidgetCallback
  : private PhWidgets::detail::NotImplemented
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::callback_type, PtCallback_t * >` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37}

```
struct PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::callback_type, PtCallback_t * >
  : private PhWidgets::detail::WidgetResourceBase< LinkT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1a087cf86c0e1201ed84ef7ad5552d7df7)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` | 
`public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1acde12e05925a7e64ccdecf80178cca71)`()` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1ae571d949b79c09338e09f3bd8ba95485)`(resource_type callback)` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1ac12d81372f79b2dfbc869f9e1de7834e)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1ad0635c79de04fdf73a3cb34d0a5f8ed5)`(resource_type callback)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1a88d5df22b8f9492a6d895954f3d6cd5d)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` | 
`public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1a7d8781d526df84e339fb658e60d86902)`() const` | 

## Members

#### `public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1a087cf86c0e1201ed84ef7ad5552d7df7)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1a087cf86c0e1201ed84ef7ad5552d7df7}

#### `public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1acde12e05925a7e64ccdecf80178cca71)`()` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1acde12e05925a7e64ccdecf80178cca71}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1ae571d949b79c09338e09f3bd8ba95485)`(resource_type callback)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1ae571d949b79c09338e09f3bd8ba95485}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1ac12d81372f79b2dfbc869f9e1de7834e)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1ac12d81372f79b2dfbc869f9e1de7834e}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1ad0635c79de04fdf73a3cb34d0a5f8ed5)`(resource_type callback)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1ad0635c79de04fdf73a3cb34d0a5f8ed5}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1a88d5df22b8f9492a6d895954f3d6cd5d)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1a88d5df22b8f9492a6d895954f3d6cd5d}

#### `public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1a7d8781d526df84e339fb658e60d86902)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_132a400bcb33450a4ffd27b4704bada37_1a7d8781d526df84e339fb658e60d86902}

# struct `PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::callback_type, void >` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751}

```
struct PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::callback_type, void >
  : private PhWidgets::detail::WidgetResourceBase< LinkT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a666ed260ffefe947090b2035b50f2b7b)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` | 
`public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1ac7315cb4f4d09750d3ff523a31721698)`()` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1ad17c0bfdcecf1aecdd9be5e67b8e14d0)`(resource_type callback)` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a5897982a703e7ea7283461486658dd20)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a15eee558ed6acfebcb4537349c54af5c)`(resource_type callback)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a3c340ab558641262b23c1824bfa16ab9)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` | 
`public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a8966b0c4cfd568dd9a30b90f49140c9e)`() const` | 

## Members

#### `public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a666ed260ffefe947090b2035b50f2b7b)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a666ed260ffefe947090b2035b50f2b7b}

#### `public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1ac7315cb4f4d09750d3ff523a31721698)`()` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1ac7315cb4f4d09750d3ff523a31721698}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1ad17c0bfdcecf1aecdd9be5e67b8e14d0)`(resource_type callback)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1ad17c0bfdcecf1aecdd9be5e67b8e14d0}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a5897982a703e7ea7283461486658dd20)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a5897982a703e7ea7283461486658dd20}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a15eee558ed6acfebcb4537349c54af5c)`(resource_type callback)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a15eee558ed6acfebcb4537349c54af5c}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a3c340ab558641262b23c1824bfa16ab9)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,void * data)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a3c340ab558641262b23c1824bfa16ab9}

#### `public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a8966b0c4cfd568dd9a30b90f49140c9e)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_1cd0fd060f0bd0a1b93085c253e2e0751_1a8966b0c4cfd568dd9a30b90f49140c9e}

# struct `PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::hotkey_type, PtHotkeyCallback_t * >` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc}

```
struct PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::hotkey_type, PtHotkeyCallback_t * >
  : private PhWidgets::detail::WidgetResourceBase< LinkT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1ac892dd36b9b8d8ffabfa69054b94337b)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` | 
`public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1ade442db9b626a7cc258610f637ab8a0f)`()` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1a4dc4093d782374fab70d6f0ee14ea046)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1ab0b6916f52c15cade36cd46498d49108)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode)` | 
`public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1a346e2aec9d1b1440071346eeb01b4ac5)`() const` | 

## Members

#### `public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1ac892dd36b9b8d8ffabfa69054b94337b)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1ac892dd36b9b8d8ffabfa69054b94337b}

#### `public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1ade442db9b626a7cc258610f637ab8a0f)`()` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1ade442db9b626a7cc258610f637ab8a0f}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1a4dc4093d782374fab70d6f0ee14ea046)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1a4dc4093d782374fab70d6f0ee14ea046}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1ab0b6916f52c15cade36cd46498d49108)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1ab0b6916f52c15cade36cd46498d49108}

#### `public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1a346e2aec9d1b1440071346eeb01b4ac5)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_15383494344aeb2b611ca33bba79577cc_1a346e2aec9d1b1440071346eeb01b4ac5}

# struct `PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::hotkey_type, void >` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04}

```
struct PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::hotkey_type, void >
  : private PhWidgets::detail::WidgetResourceBase< LinkT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1aedbb982e6f7bc0ab6495757915bdc0ad)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` | 
`public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1abbbddd21d7da845db22af25abe392f22)`()` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1a62ff7d905a45ad7709eb584dbbc5e17f)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1af693424dfe549d6604c7f92893bb912e)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode)` | 
`public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1a7545e58f6d292ca29fa8b4a44784544e)`() const` | 

## Members

#### `public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1aedbb982e6f7bc0ab6495757915bdc0ad)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1aedbb982e6f7bc0ab6495757915bdc0ad}

#### `public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1abbbddd21d7da845db22af25abe392f22)`()` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1abbbddd21d7da845db22af25abe392f22}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1a62ff7d905a45ad7709eb584dbbc5e17f)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1a62ff7d905a45ad7709eb584dbbc5e17f}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1af693424dfe549d6604c7f92893bb912e)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,Hotkeys::eHotkeys hotkey,KeyModes::eKeyModes keymode)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1af693424dfe549d6604c7f92893bb912e}

#### `public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1a7545e58f6d292ca29fa8b4a44784544e)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_12acecaeab324489a3f31a1070738fe04_1a7545e58f6d292ca29fa8b4a44784544e}

# struct `PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::raw_type, PtRawCallback_t * >` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055}

```
struct PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::raw_type, PtRawCallback_t * >
  : private PhWidgets::detail::WidgetResourceBase< LinkT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1a23e28b2beabb322d62b94a3fea61e4e4)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` | 
`public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1ab0fdc728196a70199c748275f8378aee)`()` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1ac70817c19b4ee71b844b5521b0837315)`(resource_type callback)` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1a0175a7a551743476ef760392a6d7ab6f)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1a3571c3bc999dadf1f12def1a1e883e76)`(resource_type callback)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1aa4bcf626dce22739e381cf3af51a5754)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` | 
`public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1ae4b82164412207543f56de9ed5196b26)`() const` | 

## Members

#### `public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1a23e28b2beabb322d62b94a3fea61e4e4)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1a23e28b2beabb322d62b94a3fea61e4e4}

#### `public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1ab0fdc728196a70199c748275f8378aee)`()` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1ab0fdc728196a70199c748275f8378aee}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1ac70817c19b4ee71b844b5521b0837315)`(resource_type callback)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1ac70817c19b4ee71b844b5521b0837315}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1a0175a7a551743476ef760392a6d7ab6f)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1a0175a7a551743476ef760392a6d7ab6f}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1a3571c3bc999dadf1f12def1a1e883e76)`(resource_type callback)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1a3571c3bc999dadf1f12def1a1e883e76}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1aa4bcf626dce22739e381cf3af51a5754)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1aa4bcf626dce22739e381cf3af51a5754}

#### `public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1ae4b82164412207543f56de9ed5196b26)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_100401ca8bf15aa45ee8a3d96f21ad055_1ae4b82164412207543f56de9ed5196b26}

# struct `PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::raw_type, void >` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b}

```
struct PhWidgets::detail::WidgetCallback< LinkT, WidgetResourceGroupType::WidgetCallbackGroupType::raw_type, void >
  : private PhWidgets::detail::WidgetResourceBase< LinkT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a0ef1d95edb5eedfcee7db0469cc87459)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` | 
`public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1aa52ecf8bbd5a181851f590251bd52ffe)`()` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a04f63c57c902808ff4d13994084a2e71)`(resource_type callback)` | 
`public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a3afdd46d3876367333f663cb0ced7536)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a1ac13bd13c0120cb097ef569232aed7b)`(resource_type callback)` | 
`public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1af590e8820272ae0705988b51f6cddcaf)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` | 
`public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a9a3564f7204f7a516ed699783cebdb8d)`() const` | 

## Members

#### `public inline  `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a0ef1d95edb5eedfcee7db0469cc87459)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget,LinkT arg)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a0ef1d95edb5eedfcee7db0469cc87459}

#### `public inline  `[`~WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1aa52ecf8bbd5a181851f590251bd52ffe)`()` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1aa52ecf8bbd5a181851f590251bd52ffe}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a04f63c57c902808ff4d13994084a2e71)`(resource_type callback)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a04f63c57c902808ff4d13994084a2e71}

#### `public inline void `[`add`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a3afdd46d3876367333f663cb0ced7536)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a3afdd46d3876367333f663cb0ced7536}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a1ac13bd13c0120cb097ef569232aed7b)`(resource_type callback)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a1ac13bd13c0120cb097ef569232aed7b}

#### `public inline void `[`remove`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1af590e8820272ae0705988b51f6cddcaf)`(int(*)(PtWidget_t *, void *, PtCallbackInfo_t *) callback,`[`Events::eEvents`](#struct_ph_widgets_1_1_events_1ac3aa0cbda0ae3cb098935a22b549e23d)` event,void * data)` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1af590e8820272ae0705988b51f6cddcaf}

#### `public inline PtCallbackList_t * `[`get`](#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a9a3564f7204f7a516ed699783cebdb8d)`() const` {#struct_ph_widgets_1_1detail_1_1_widget_callback_3_01_link_t_00_01_widget_resource_group_type_1_16a6610de6e6c94ed030911cef2b9365b_1a9a3564f7204f7a516ed699783cebdb8d}

# struct `PhWidgets::detail::WidgetCallbacksBase` {#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<class LinkT,class ResourceT>`  <br/>`inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceT > `[`resource`](#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a282792a339f48553fca41357fc20e77b)`(const LinkT indx) const` | 
`protected `[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * `[`_widget`](#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a5a87b3918f571514eb738f6c3be2b6de) | 
`protected inline  `[`WidgetCallbacksBase`](#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a64036a8cf7c93bb5792548860cdbe283)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetCallbacksBase`](#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a1e0a40e5b5ed985ae48ba5e1d2f98e44)`()` | 

## Members

#### `public template<class LinkT,class ResourceT>`  <br/>`inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceT > `[`resource`](#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a282792a339f48553fca41357fc20e77b)`(const LinkT indx) const` {#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a282792a339f48553fca41357fc20e77b}

#### `protected `[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * `[`_widget`](#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a5a87b3918f571514eb738f6c3be2b6de) {#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a5a87b3918f571514eb738f6c3be2b6de}

#### `protected inline  `[`WidgetCallbacksBase`](#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a64036a8cf7c93bb5792548860cdbe283)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a64036a8cf7c93bb5792548860cdbe283}

#### `protected inline  `[`~WidgetCallbacksBase`](#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a1e0a40e5b5ed985ae48ba5e1d2f98e44)`()` {#struct_ph_widgets_1_1detail_1_1_widget_callbacks_base_1a1e0a40e5b5ed985ae48ba5e1d2f98e44}

# namespace `PhWidgets::detail::def_help` {#namespace_ph_widgets_1_1detail_1_1def__help}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`PhWidgets::detail::def_help::BasePrevType`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_base_prev_type) | 
`struct `[`PhWidgets::detail::def_help::Define`](#struct_ph_widgets_1_1detail_1_1def__help_1_1_define) | 

# struct `PhWidgets::detail::def_help::BasePrevType` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_base_prev_type}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `PhWidgets::detail::def_orig` {#namespace_ph_widgets_1_1detail_1_1def__orig}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`PhWidgets::detail::def_orig::Alloc`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_alloc) | 
`struct `[`PhWidgets::detail::def_orig::ArgumentType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type) | 
`struct `[`PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg6fafa92cbb3989ed930b8d17340074de) | 
`struct `[`PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksT, ArgT, ResourceGroupT, ResourceT >`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f) | 
`struct `[`PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsT, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_803c6284125ac9bcba823854ea95d06e) | 
`struct `[`PhWidgets::detail::def_orig::Array`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_array) | 
`struct `[`PhWidgets::detail::def_orig::Boolean`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_boolean) | 
`struct `[`PhWidgets::detail::def_orig::Color`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_color) | 
`struct `[`PhWidgets::detail::def_orig::Complex`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_complex) | 
`struct `[`PhWidgets::detail::def_orig::Flag`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_flag) | 
`struct `[`PhWidgets::detail::def_orig::Function`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_function) | 
`struct `[`PhWidgets::detail::def_orig::Image`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_image) | 
`struct `[`PhWidgets::detail::def_orig::Link`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link) | 
`struct `[`PhWidgets::detail::def_orig::Link< PrevT, LinkT, PtCallback_t * >`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_3_01_prev_t_00_01_link_t_00_01_pt_callback__t_01_5_01_4) | 
`struct `[`PhWidgets::detail::def_orig::Link< PrevT, LinkT, PtHotkeyCallback_t * >`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_3_01_prev_t_00_01_link_t_00_01_pt_hotkey_callback__t_01_5_01_4) | 
`struct `[`PhWidgets::detail::def_orig::Link< PrevT, LinkT, PtRawCallback_t * >`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_3_01_prev_t_00_01_link_t_00_01_pt_raw_callback__t_01_5_01_4) | 
`struct `[`PhWidgets::detail::def_orig::LinkType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type) | 
`struct `[`PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksBase, LinkT, ResourceGroupT >`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c3387fdfd257cc209ad0c0e6cd239e80f) | 
`struct `[`PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksT, LinkT, ResourceGroupT >`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_cc6ce6455c1710d72b36c9458b2baa93c) | 
`struct `[`PhWidgets::detail::def_orig::LinkType< WidgetArgumentsT, WidgetCallbacksBase, LinkT, ResourceGroupT >`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1) | 
`struct `[`PhWidgets::detail::def_orig::Pointer`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_pointer) | 
`struct `[`PhWidgets::detail::def_orig::Scalar`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_scalar) | 
`struct `[`PhWidgets::detail::def_orig::String`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_string) | 
`struct `[`PhWidgets::detail::def_orig::Struct`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_struct) | 

# struct `PhWidgets::detail::def_orig::Alloc` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_alloc}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::ArgumentType` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments)` `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1ac66d3d69188dc7a02b58bdfafb3f84e9) | 
`public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1a1f2031ed5d120f519f4664ff4802929d) | 
`public inline  `[`ArgumentType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1a06de31c10141eb9b4c59bdbc77dd62a6)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 

## Members

#### `public `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments)` `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1ac66d3d69188dc7a02b58bdfafb3f84e9) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1ac66d3d69188dc7a02b58bdfafb3f84e9}

#### `public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1a1f2031ed5d120f519f4664ff4802929d) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1a1f2031ed5d120f519f4664ff4802929d}

#### `public inline  `[`ArgumentType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1a06de31c10141eb9b4c59bdbc77dd62a6)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1a06de31c10141eb9b4c59bdbc77dd62a6}

# struct `PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg6fafa92cbb3989ed930b8d17340074de}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg6fafa92cbb3989ed930b8d17340074de_1ad3128aa1089fe44dc676768f74feeeb6) | 
`public inline  `[`ArgumentType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg6fafa92cbb3989ed930b8d17340074de_1ae30a248e3d07af62e637825638d529da)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 

## Members

#### `public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg6fafa92cbb3989ed930b8d17340074de_1ad3128aa1089fe44dc676768f74feeeb6) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg6fafa92cbb3989ed930b8d17340074de_1ad3128aa1089fe44dc676768f74feeeb6}

#### `public inline  `[`ArgumentType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg6fafa92cbb3989ed930b8d17340074de_1ae30a248e3d07af62e637825638d529da)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg6fafa92cbb3989ed930b8d17340074de_1ae30a248e3d07af62e637825638d529da}

# struct `PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksT, ArgT, ResourceGroupT, ResourceT >` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f_1a1fe0dbbf106e06c35803900e6f6c00a3) | 
`public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f_1a7126716e463e7445d77560a627700d18) | 
`public inline  `[`ArgumentType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f_1a4b9873f9d78cdb0e56d8014e29639d1d)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 

## Members

#### `public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f_1a1fe0dbbf106e06c35803900e6f6c00a3) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f_1a1fe0dbbf106e06c35803900e6f6c00a3}

#### `public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f_1a7126716e463e7445d77560a627700d18) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f_1a7126716e463e7445d77560a627700d18}

#### `public inline  `[`ArgumentType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f_1a4b9873f9d78cdb0e56d8014e29639d1d)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widg40cb6ccdccec5f64d7436e231476e97f_1a4b9873f9d78cdb0e56d8014e29639d1d}

# struct `PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsT, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_803c6284125ac9bcba823854ea95d06e}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_803c6284125ac9bcba823854ea95d06e_1a255792b0d728239879c21d8ed3453b39) | 
`public inline  `[`ArgumentType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_803c6284125ac9bcba823854ea95d06e_1a2647c499ebb6025d5145c6693446d865)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 

## Members

#### `public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_803c6284125ac9bcba823854ea95d06e_1a255792b0d728239879c21d8ed3453b39) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_803c6284125ac9bcba823854ea95d06e_1a255792b0d728239879c21d8ed3453b39}

#### `public inline  `[`ArgumentType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_803c6284125ac9bcba823854ea95d06e_1a2647c499ebb6025d5145c6693446d865)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_803c6284125ac9bcba823854ea95d06e_1a2647c499ebb6025d5145c6693446d865}

# struct `PhWidgets::detail::def_orig::Array` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_array}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Boolean` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_boolean}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Color` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_color}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Complex` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_complex}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Flag` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_flag}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Function` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_function}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Image` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_image}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Link` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Link< PrevT, LinkT, PtCallback_t * >` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_3_01_prev_t_00_01_link_t_00_01_pt_callback__t_01_5_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Link< PrevT, LinkT, PtHotkeyCallback_t * >` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_3_01_prev_t_00_01_link_t_00_01_pt_hotkey_callback__t_01_5_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Link< PrevT, LinkT, PtRawCallback_t * >` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_3_01_prev_t_00_01_link_t_00_01_pt_raw_callback__t_01_5_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::LinkType` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1a2ca4e2ad14a5a3837ef17f5c86a68ab1) | 
`public `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks)` `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1ae9380e45be9498cd6b1dc0ac53ea34dc) | 
`public inline  `[`LinkType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1a938db5de08d1b187850fc1e853b0f5a4)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 

## Members

#### `public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1a2ca4e2ad14a5a3837ef17f5c86a68ab1) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1a2ca4e2ad14a5a3837ef17f5c86a68ab1}

#### `public `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks)` `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1ae9380e45be9498cd6b1dc0ac53ea34dc) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1ae9380e45be9498cd6b1dc0ac53ea34dc}

#### `public inline  `[`LinkType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1a938db5de08d1b187850fc1e853b0f5a4)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1a938db5de08d1b187850fc1e853b0f5a4}

# struct `PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksBase, LinkT, ResourceGroupT >` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c3387fdfd257cc209ad0c0e6cd239e80f}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c3387fdfd257cc209ad0c0e6cd239e80f_1afc2b6832d08f94b3214e9377e5c88ba2) | 
`public inline  `[`LinkType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c3387fdfd257cc209ad0c0e6cd239e80f_1a22fcac116157335d64d1823f2b373bab)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 

## Members

#### `public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c3387fdfd257cc209ad0c0e6cd239e80f_1afc2b6832d08f94b3214e9377e5c88ba2) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c3387fdfd257cc209ad0c0e6cd239e80f_1afc2b6832d08f94b3214e9377e5c88ba2}

#### `public inline  `[`LinkType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c3387fdfd257cc209ad0c0e6cd239e80f_1a22fcac116157335d64d1823f2b373bab)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c3387fdfd257cc209ad0c0e6cd239e80f_1a22fcac116157335d64d1823f2b373bab}

# struct `PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksT, LinkT, ResourceGroupT >` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_cc6ce6455c1710d72b36c9458b2baa93c}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_cc6ce6455c1710d72b36c9458b2baa93c_1aac458dae5357cd380ac5f77561c04a4d) | 
`public inline  `[`LinkType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_cc6ce6455c1710d72b36c9458b2baa93c_1ab157aae81e71e37a5861b4ca20141a79)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 

## Members

#### `public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_cc6ce6455c1710d72b36c9458b2baa93c_1aac458dae5357cd380ac5f77561c04a4d) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_cc6ce6455c1710d72b36c9458b2baa93c_1aac458dae5357cd380ac5f77561c04a4d}

#### `public inline  `[`LinkType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_cc6ce6455c1710d72b36c9458b2baa93c_1ab157aae81e71e37a5861b4ca20141a79)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_cc6ce6455c1710d72b36c9458b2baa93c_1ab157aae81e71e37a5861b4ca20141a79}

# struct `PhWidgets::detail::def_orig::LinkType< WidgetArgumentsT, WidgetCallbacksBase, LinkT, ResourceGroupT >` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1_1a88bb87ae63a4f628fc27c79b1b6c6252) | 
`public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1_1a59bddb1688e3675dd1356895d232fcf1) | 
`public inline  `[`LinkType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1_1a3527d467a331992f88930e437a24009d)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 

## Members

#### `public WidgetArguments `[`argument`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1_1a88bb87ae63a4f628fc27c79b1b6c6252) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1_1a88bb87ae63a4f628fc27c79b1b6c6252}

#### `public WidgetCallbacks `[`callback`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1_1a59bddb1688e3675dd1356895d232fcf1) {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1_1a59bddb1688e3675dd1356895d232fcf1}

#### `public inline  `[`LinkType`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1_1a3527d467a331992f88930e437a24009d)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call63468fa0532b349c0ab1ec21657547b1_1a3527d467a331992f88930e437a24009d}

# struct `PhWidgets::detail::def_orig::Pointer` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_pointer}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Scalar` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_scalar}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::String` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_string}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::Struct` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_struct}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `PhWidgets::detail::flag_detail` {#namespace_ph_widgets_1_1detail_1_1flag__detail}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`PhWidgets::detail::flag_detail::mask_type`](#struct_ph_widgets_1_1detail_1_1flag__detail_1_1mask__type) | 
`struct `[`PhWidgets::detail::flag_detail::mask_type< bool >`](#struct_ph_widgets_1_1detail_1_1flag__detail_1_1mask__type_3_01bool_01_4) | 

# struct `PhWidgets::detail::flag_detail::mask_type` {#struct_ph_widgets_1_1detail_1_1flag__detail_1_1mask__type}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::flag_detail::mask_type< bool >` {#struct_ph_widgets_1_1detail_1_1flag__detail_1_1mask__type_3_01bool_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `std` {#namespacestd}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<typename T>`  <br/>`inline T `[`stot`](#basic__string__ex_8h_1a8ee94287df3282d8a5798d78a7804f91)`(const char * s,int base)`            | 
`public template<typename T>`  <br/>`inline T `[`stot`](#basic__string__ex_8h_1a1bcd2fd56e6e6e7d5c3713407eafee94)`(const std::string & s,int base)`            | 
`public inline int `[`stoi`](#basic__string__ex_8h_1a29009a945042e51adbe46663cefc2993)`(const std::string & s,int base)`            | 
`public inline long `[`stol`](#basic__string__ex_8h_1a73671304466ec77efeac5409862199c8)`(const std::string & s,int base)`            | 
`public inline unsigned long `[`stoul`](#basic__string__ex_8h_1ad4e86cb4cbcd5413db7c7b5af721f713)`(const std::string & s,int base)`            | 
`public inline float `[`stof`](#basic__string__ex_8h_1a9beabee3656ccd250ed660c36bd70d4b)`(const std::string & s)`            | 
`public inline double `[`stod`](#basic__string__ex_8h_1a8a6b94d6070cab519ef43f03c2edc76f)`(const std::string & s)`            | 
`public inline double `[`stold`](#basic__string__ex_8h_1a8b8ae775ca6d71995e0b74e5503d9cd3)`(const std::string & s)`            | 
`public inline std::string `[`to_string`](#basic__string__ex_8h_1ade0fe3d4801e62d97aa2101337d0bef1)`(int value,int radix)`            | 
`public inline std::string `[`to_string`](#basic__string__ex_8h_1a5b062c1449eef43a502a7efb9634590b)`(unsigned long value)`            | 
`public inline std::string `[`to_string`](#basic__string__ex_8h_1abd7996e9d66ac3da03cda71285e8bae3)`(bool value)`            | 
`public inline std::string `[`to_string`](#basic__string__ex_8h_1aa1338f9ac99003cf269b7b9239c59d64)`(float value)`            | 
`public inline std::string `[`to_string`](#basic__string__ex_8h_1ac0daffc40afc320fa74261bbd870cbbd)`(double value)`            | 
`public inline std::string `[`to_string`](#basic__string__ex_8h_1ab727f0244f0c9663bacbfb110543fb01)`(const char * x)`            | 
`public inline std::string `[`to_string`](#basic__string__ex_8h_1aa3eda6349a3135fc28c64fa7ba56ddc3)`(const std::string & x)`            | 
`public template<typename T>`  <br/>`inline std::string `[`to_string`](#basic__string__ex_8h_1ae34c9a736da52e5f736a22e343f3a554)`(const T & t)`            | 
`struct `[`std::bool_constant`](#structstd_1_1bool__constant) | 
`struct `[`std::Cat_base`](#structstd_1_1_cat__base) | 
`struct `[`std::enable_if`](#structstd_1_1enable__if) | 
`struct `[`std::enable_if< true, T >`](#structstd_1_1enable__if_3_01true_00_01_t_01_4) | 
`struct `[`std::integral_constant`](#structstd_1_1integral__constant) | 
`struct `[`std::is_const`](#structstd_1_1is__const) | 
`struct `[`std::is_const< const T * >`](#structstd_1_1is__const_3_01const_01_t_01_5_01_4) | 
`struct `[`std::is_const< const volatile T * >`](#structstd_1_1is__const_3_01const_01volatile_01_t_01_5_01_4) | 
`struct `[`std::is_floating_point`](#structstd_1_1is__floating__point) | 
`struct `[`std::is_integral`](#structstd_1_1is__integral) | 
`struct `[`std::is_same`](#structstd_1_1is__same) | 
`struct `[`std::is_same< T, T >`](#structstd_1_1is__same_3_01_t_00_01_t_01_4) | 
`struct `[`std::is_signed`](#structstd_1_1is__signed) | 
`struct `[`std::is_unsigned`](#structstd_1_1is__unsigned) | 
`struct `[`std::remove_const`](#structstd_1_1remove__const) | 
`struct `[`std::remove_const< const T * >`](#structstd_1_1remove__const_3_01const_01_t_01_5_01_4) | 
`struct `[`std::remove_const< const T >`](#structstd_1_1remove__const_3_01const_01_t_01_4) | 
`struct `[`std::remove_const< const volatile T * >`](#structstd_1_1remove__const_3_01const_01volatile_01_t_01_5_01_4) | 
`struct `[`std::remove_const< const volatile T >`](#structstd_1_1remove__const_3_01const_01volatile_01_t_01_4) | 
`struct `[`std::remove_cv`](#structstd_1_1remove__cv) | 
`struct `[`std::remove_reference`](#structstd_1_1remove__reference) | 
`struct `[`std::remove_reference< T & >`](#structstd_1_1remove__reference_3_01_t_01_6_01_4) | 
`struct `[`std::remove_volatile`](#structstd_1_1remove__volatile) | 
`struct `[`std::remove_volatile< volatile T * >`](#structstd_1_1remove__volatile_3_01volatile_01_t_01_5_01_4) | 
`struct `[`std::remove_volatile< volatile T >`](#structstd_1_1remove__volatile_3_01volatile_01_t_01_4) | 

## Members

#### `public template<typename T>`  <br/>`inline T `[`stot`](#basic__string__ex_8h_1a8ee94287df3282d8a5798d78a7804f91)`(const char * s,int base)` {#basic__string__ex_8h_1a8ee94287df3282d8a5798d78a7804f91}

#### `public template<typename T>`  <br/>`inline T `[`stot`](#basic__string__ex_8h_1a1bcd2fd56e6e6e7d5c3713407eafee94)`(const std::string & s,int base)` {#basic__string__ex_8h_1a1bcd2fd56e6e6e7d5c3713407eafee94}

#### `public inline int `[`stoi`](#basic__string__ex_8h_1a29009a945042e51adbe46663cefc2993)`(const std::string & s,int base)` {#basic__string__ex_8h_1a29009a945042e51adbe46663cefc2993}

#### `public inline long `[`stol`](#basic__string__ex_8h_1a73671304466ec77efeac5409862199c8)`(const std::string & s,int base)` {#basic__string__ex_8h_1a73671304466ec77efeac5409862199c8}

#### `public inline unsigned long `[`stoul`](#basic__string__ex_8h_1ad4e86cb4cbcd5413db7c7b5af721f713)`(const std::string & s,int base)` {#basic__string__ex_8h_1ad4e86cb4cbcd5413db7c7b5af721f713}

#### `public inline float `[`stof`](#basic__string__ex_8h_1a9beabee3656ccd250ed660c36bd70d4b)`(const std::string & s)` {#basic__string__ex_8h_1a9beabee3656ccd250ed660c36bd70d4b}

#### `public inline double `[`stod`](#basic__string__ex_8h_1a8a6b94d6070cab519ef43f03c2edc76f)`(const std::string & s)` {#basic__string__ex_8h_1a8a6b94d6070cab519ef43f03c2edc76f}

#### `public inline double `[`stold`](#basic__string__ex_8h_1a8b8ae775ca6d71995e0b74e5503d9cd3)`(const std::string & s)` {#basic__string__ex_8h_1a8b8ae775ca6d71995e0b74e5503d9cd3}

#### `public inline std::string `[`to_string`](#basic__string__ex_8h_1ade0fe3d4801e62d97aa2101337d0bef1)`(int value,int radix)` {#basic__string__ex_8h_1ade0fe3d4801e62d97aa2101337d0bef1}

#### `public inline std::string `[`to_string`](#basic__string__ex_8h_1a5b062c1449eef43a502a7efb9634590b)`(unsigned long value)` {#basic__string__ex_8h_1a5b062c1449eef43a502a7efb9634590b}

#### `public inline std::string `[`to_string`](#basic__string__ex_8h_1abd7996e9d66ac3da03cda71285e8bae3)`(bool value)` {#basic__string__ex_8h_1abd7996e9d66ac3da03cda71285e8bae3}

#### `public inline std::string `[`to_string`](#basic__string__ex_8h_1aa1338f9ac99003cf269b7b9239c59d64)`(float value)` {#basic__string__ex_8h_1aa1338f9ac99003cf269b7b9239c59d64}

#### `public inline std::string `[`to_string`](#basic__string__ex_8h_1ac0daffc40afc320fa74261bbd870cbbd)`(double value)` {#basic__string__ex_8h_1ac0daffc40afc320fa74261bbd870cbbd}

#### `public inline std::string `[`to_string`](#basic__string__ex_8h_1ab727f0244f0c9663bacbfb110543fb01)`(const char * x)` {#basic__string__ex_8h_1ab727f0244f0c9663bacbfb110543fb01}

#### `public inline std::string `[`to_string`](#basic__string__ex_8h_1aa3eda6349a3135fc28c64fa7ba56ddc3)`(const std::string & x)` {#basic__string__ex_8h_1aa3eda6349a3135fc28c64fa7ba56ddc3}

#### `public template<typename T>`  <br/>`inline std::string `[`to_string`](#basic__string__ex_8h_1ae34c9a736da52e5f736a22e343f3a554)`(const T & t)` {#basic__string__ex_8h_1ae34c9a736da52e5f736a22e343f3a554}

# struct `std::bool_constant` {#structstd_1_1bool__constant}

```
struct std::bool_constant
  : public std::integral_constant< bool, Val >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::Cat_base` {#structstd_1_1_cat__base}

```
struct std::Cat_base
  : public std::integral_constant< bool, Val >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::enable_if` {#structstd_1_1enable__if}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::enable_if< true, T >` {#structstd_1_1enable__if_3_01true_00_01_t_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::integral_constant` {#structstd_1_1integral__constant}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`operator value_type`](#structstd_1_1integral__constant_1a3fea64dabae6c37e90402baec32e35c7)`() const` | 
`public inline value_type `[`operator()`](#structstd_1_1integral__constant_1ac93088248175c4951d1827438a10192a)`() const` | 

## Members

#### `public inline  `[`operator value_type`](#structstd_1_1integral__constant_1a3fea64dabae6c37e90402baec32e35c7)`() const` {#structstd_1_1integral__constant_1a3fea64dabae6c37e90402baec32e35c7}

#### `public inline value_type `[`operator()`](#structstd_1_1integral__constant_1ac93088248175c4951d1827438a10192a)`() const` {#structstd_1_1integral__constant_1ac93088248175c4951d1827438a10192a}

# struct `std::is_const` {#structstd_1_1is__const}

```
struct std::is_const
  : public std::integral_constant< bool, false >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::is_const< const T * >` {#structstd_1_1is__const_3_01const_01_t_01_5_01_4}

```
struct std::is_const< const T * >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::is_const< const volatile T * >` {#structstd_1_1is__const_3_01const_01volatile_01_t_01_5_01_4}

```
struct std::is_const< const volatile T * >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::is_floating_point` {#structstd_1_1is__floating__point}

```
struct std::is_floating_point
  : public std::detail::is_floating_point< remove_cv< T >::type >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::is_integral` {#structstd_1_1is__integral}

```
struct std::is_integral
  : public std::detail::is_integral< remove_cv< T >::type >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::is_same` {#structstd_1_1is__same}

```
struct std::is_same
  : public std::integral_constant< bool, false >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::is_same< T, T >` {#structstd_1_1is__same_3_01_t_00_01_t_01_4}

```
struct std::is_same< T, T >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::is_signed` {#structstd_1_1is__signed}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::is_unsigned` {#structstd_1_1is__unsigned}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_const` {#structstd_1_1remove__const}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_const< const T * >` {#structstd_1_1remove__const_3_01const_01_t_01_5_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_const< const T >` {#structstd_1_1remove__const_3_01const_01_t_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_const< const volatile T * >` {#structstd_1_1remove__const_3_01const_01volatile_01_t_01_5_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_const< const volatile T >` {#structstd_1_1remove__const_3_01const_01volatile_01_t_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_cv` {#structstd_1_1remove__cv}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_reference` {#structstd_1_1remove__reference}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_reference< T & >` {#structstd_1_1remove__reference_3_01_t_01_6_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_volatile` {#structstd_1_1remove__volatile}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_volatile< volatile T * >` {#structstd_1_1remove__volatile_3_01volatile_01_t_01_5_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::remove_volatile< volatile T >` {#structstd_1_1remove__volatile_3_01volatile_01_t_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `std::detail` {#namespacestd_1_1detail}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`std::detail::is_floating_point`](#structstd_1_1detail_1_1is__floating__point) | 
`struct `[`std::detail::is_floating_point< double >`](#structstd_1_1detail_1_1is__floating__point_3_01double_01_4) | 
`struct `[`std::detail::is_floating_point< float >`](#structstd_1_1detail_1_1is__floating__point_3_01float_01_4) | 
`struct `[`std::detail::is_floating_point< long double >`](#structstd_1_1detail_1_1is__floating__point_3_01long_01double_01_4) | 
`struct `[`std::detail::is_integral`](#structstd_1_1detail_1_1is__integral) | 
`struct `[`std::detail::is_integral< bool >`](#structstd_1_1detail_1_1is__integral_3_01bool_01_4) | 
`struct `[`std::detail::is_integral< char >`](#structstd_1_1detail_1_1is__integral_3_01char_01_4) | 
`struct `[`std::detail::is_integral< int >`](#structstd_1_1detail_1_1is__integral_3_01int_01_4) | 
`struct `[`std::detail::is_integral< long int >`](#structstd_1_1detail_1_1is__integral_3_01long_01int_01_4) | 
`struct `[`std::detail::is_integral< short int >`](#structstd_1_1detail_1_1is__integral_3_01short_01int_01_4) | 
`struct `[`std::detail::is_integral< signed char >`](#structstd_1_1detail_1_1is__integral_3_01signed_01char_01_4) | 
`struct `[`std::detail::is_integral< unsigned char >`](#structstd_1_1detail_1_1is__integral_3_01unsigned_01char_01_4) | 
`struct `[`std::detail::is_integral< unsigned int >`](#structstd_1_1detail_1_1is__integral_3_01unsigned_01int_01_4) | 
`struct `[`std::detail::is_integral< unsigned long int >`](#structstd_1_1detail_1_1is__integral_3_01unsigned_01long_01int_01_4) | 
`struct `[`std::detail::is_integral< unsigned short int >`](#structstd_1_1detail_1_1is__integral_3_01unsigned_01short_01int_01_4) | 
`struct `[`std::detail::is_integral< wchar_t >`](#structstd_1_1detail_1_1is__integral_3_01wchar__t_01_4) | 
`struct `[`std::detail::SignedComparer`](#structstd_1_1detail_1_1_signed_comparer) | 
`struct `[`std::detail::SignUnsignChooser`](#structstd_1_1detail_1_1_sign_unsign_chooser) | 
`struct `[`std::detail::SignUnsignChooser< false >`](#structstd_1_1detail_1_1_sign_unsign_chooser_3_01false_01_4) | 
`struct `[`std::detail::SignUnsignChooser< true >`](#structstd_1_1detail_1_1_sign_unsign_chooser_3_01true_01_4) | 
`struct `[`std::detail::UnsignedComparer`](#structstd_1_1detail_1_1_unsigned_comparer) | 

# struct `std::detail::is_floating_point` {#structstd_1_1detail_1_1is__floating__point}

```
struct std::detail::is_floating_point
  : public std::integral_constant< bool, false >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_floating_point< double >` {#structstd_1_1detail_1_1is__floating__point_3_01double_01_4}

```
struct std::detail::is_floating_point< double >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_floating_point< float >` {#structstd_1_1detail_1_1is__floating__point_3_01float_01_4}

```
struct std::detail::is_floating_point< float >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_floating_point< long double >` {#structstd_1_1detail_1_1is__floating__point_3_01long_01double_01_4}

```
struct std::detail::is_floating_point< long double >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral` {#structstd_1_1detail_1_1is__integral}

```
struct std::detail::is_integral
  : public std::integral_constant< bool, false >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< bool >` {#structstd_1_1detail_1_1is__integral_3_01bool_01_4}

```
struct std::detail::is_integral< bool >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< char >` {#structstd_1_1detail_1_1is__integral_3_01char_01_4}

```
struct std::detail::is_integral< char >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< int >` {#structstd_1_1detail_1_1is__integral_3_01int_01_4}

```
struct std::detail::is_integral< int >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< long int >` {#structstd_1_1detail_1_1is__integral_3_01long_01int_01_4}

```
struct std::detail::is_integral< long int >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< short int >` {#structstd_1_1detail_1_1is__integral_3_01short_01int_01_4}

```
struct std::detail::is_integral< short int >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< signed char >` {#structstd_1_1detail_1_1is__integral_3_01signed_01char_01_4}

```
struct std::detail::is_integral< signed char >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< unsigned char >` {#structstd_1_1detail_1_1is__integral_3_01unsigned_01char_01_4}

```
struct std::detail::is_integral< unsigned char >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< unsigned int >` {#structstd_1_1detail_1_1is__integral_3_01unsigned_01int_01_4}

```
struct std::detail::is_integral< unsigned int >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< unsigned long int >` {#structstd_1_1detail_1_1is__integral_3_01unsigned_01long_01int_01_4}

```
struct std::detail::is_integral< unsigned long int >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< unsigned short int >` {#structstd_1_1detail_1_1is__integral_3_01unsigned_01short_01int_01_4}

```
struct std::detail::is_integral< unsigned short int >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::is_integral< wchar_t >` {#structstd_1_1detail_1_1is__integral_3_01wchar__t_01_4}

```
struct std::detail::is_integral< wchar_t >
  : public std::integral_constant< bool, true >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::SignedComparer` {#structstd_1_1detail_1_1_signed_comparer}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::SignUnsignChooser` {#structstd_1_1detail_1_1_sign_unsign_chooser}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::SignUnsignChooser< false >` {#structstd_1_1detail_1_1_sign_unsign_chooser_3_01false_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::SignUnsignChooser< true >` {#structstd_1_1detail_1_1_sign_unsign_chooser_3_01true_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::UnsignedComparer` {#structstd_1_1detail_1_1_unsigned_comparer}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `std::details` {#namespacestd_1_1details}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`std::details::minus`](#structstd_1_1details_1_1minus) | 
`struct `[`std::details::minus< false >`](#structstd_1_1details_1_1minus_3_01false_01_4) | 
`struct `[`std::details::minus< true >`](#structstd_1_1details_1_1minus_3_01true_01_4) | 

# struct `std::details::minus` {#structstd_1_1details_1_1minus}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::details::minus< false >` {#structstd_1_1details_1_1minus_3_01false_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::details::minus< true >` {#structstd_1_1details_1_1minus_3_01true_01_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# namespace `std::mystd` {#namespacestd_1_1mystd}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`class `[`std::mystd::exception`](#classstd_1_1mystd_1_1exception) | 

# class `std::mystd::exception` {#classstd_1_1mystd_1_1exception}

```
class std::mystd::exception
  : public exception
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`exception`](#classstd_1_1mystd_1_1exception_1abfac3846b68fb86b01a915384170b345)`(const char * what)` | 
`public inline virtual const char * `[`what`](#classstd_1_1mystd_1_1exception_1a0a8bb04390cd9bed55a91778c0326fd2)`() const` | 

## Members

#### `public inline  `[`exception`](#classstd_1_1mystd_1_1exception_1abfac3846b68fb86b01a915384170b345)`(const char * what)` {#classstd_1_1mystd_1_1exception_1abfac3846b68fb86b01a915384170b345}

#### `public inline virtual const char * `[`what`](#classstd_1_1mystd_1_1exception_1a0a8bb04390cd9bed55a91778c0326fd2)`() const` {#classstd_1_1mystd_1_1exception_1a0a8bb04390cd9bed55a91778c0326fd2}

# namespace `stdex` {#namespacestdex}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`struct `[`stdex::type_zero`](#structstdex_1_1type__zero) | 
`struct `[`stdex::type_zero< const T[N]>`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4) | 
`struct `[`stdex::type_zero< T[N]>`](#structstdex_1_1type__zero_3_01_t[_n]_4) | 

# struct `stdex::type_zero` {#structstdex_1_1type__zero}

```
struct stdex::type_zero
  : public T
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`type_zero`](#structstdex_1_1type__zero_1a86a5175a52de46f277b5678d027fe347)`()` | 

## Members

#### `public inline  `[`type_zero`](#structstdex_1_1type__zero_1a86a5175a52de46f277b5678d027fe347)`()` {#structstdex_1_1type__zero_1a86a5175a52de46f277b5678d027fe347}

# struct `stdex::type_zero< const T[N]>` {#structstdex_1_1type__zero_3_01const_01_t[_n]_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public array_t `[`data`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a31970c245c28e7dd5ea6433984ff2249) | 
`public inline  `[`type_zero`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a2f28d8c97def191d5371adb4bbbf878a)`()` | 
`public inline T & `[`operator[]`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1aa248c8645f3ec3658be7840657c7932a)`(int n)` | 
`public inline const T & `[`operator[]`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1adf3e318baf6e133981b4f4f79e2d1ab4)`(int n) const` | 
`public inline T & `[`operator*`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a1456aef096650ad15096b8d26eb296ac)`()` | 
`public inline const T & `[`operator*`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a5c8685125fb9767de3e49e98e42f6299)`() const` | 
`public inline  `[`operator array_t &`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a0317fecd34d22ddd00270035f9e2574d)`()` | 
`public inline  `[`operator const array_t &`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a48056e539965825b82d16401cce688cb)`() const` | 

## Members

#### `public array_t `[`data`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a31970c245c28e7dd5ea6433984ff2249) {#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a31970c245c28e7dd5ea6433984ff2249}

#### `public inline  `[`type_zero`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a2f28d8c97def191d5371adb4bbbf878a)`()` {#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a2f28d8c97def191d5371adb4bbbf878a}

#### `public inline T & `[`operator[]`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1aa248c8645f3ec3658be7840657c7932a)`(int n)` {#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1aa248c8645f3ec3658be7840657c7932a}

#### `public inline const T & `[`operator[]`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1adf3e318baf6e133981b4f4f79e2d1ab4)`(int n) const` {#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1adf3e318baf6e133981b4f4f79e2d1ab4}

#### `public inline T & `[`operator*`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a1456aef096650ad15096b8d26eb296ac)`()` {#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a1456aef096650ad15096b8d26eb296ac}

#### `public inline const T & `[`operator*`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a5c8685125fb9767de3e49e98e42f6299)`() const` {#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a5c8685125fb9767de3e49e98e42f6299}

#### `public inline  `[`operator array_t &`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a0317fecd34d22ddd00270035f9e2574d)`()` {#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a0317fecd34d22ddd00270035f9e2574d}

#### `public inline  `[`operator const array_t &`](#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a48056e539965825b82d16401cce688cb)`() const` {#structstdex_1_1type__zero_3_01const_01_t[_n]_4_1a48056e539965825b82d16401cce688cb}

# struct `stdex::type_zero< T[N]>` {#structstdex_1_1type__zero_3_01_t[_n]_4}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public array_t `[`data`](#structstdex_1_1type__zero_3_01_t[_n]_4_1aa101b7ad1f84bb1552ac5c0ef38324e0) | 
`public inline  `[`type_zero`](#structstdex_1_1type__zero_3_01_t[_n]_4_1a2cef47c9054b8856e5b4bd6a9754bdd4)`()` | 
`public inline T & `[`operator[]`](#structstdex_1_1type__zero_3_01_t[_n]_4_1a808da34a870764e8c743170d75eddd36)`(int n)` | 
`public inline const T & `[`operator[]`](#structstdex_1_1type__zero_3_01_t[_n]_4_1a1fad183e49b2cfdfe56e86563c99a6c6)`(int n) const` | 
`public inline T & `[`operator*`](#structstdex_1_1type__zero_3_01_t[_n]_4_1ae18991c1ad0a55ed7edaa6781bfc9561)`()` | 
`public inline const T & `[`operator*`](#structstdex_1_1type__zero_3_01_t[_n]_4_1aa997d40bd065b61f0b3109883734092a)`() const` | 
`public inline  `[`operator array_t &`](#structstdex_1_1type__zero_3_01_t[_n]_4_1a24774a39088dafa7f39c961ee074a6dd)`()` | 
`public inline  `[`operator const array_t &`](#structstdex_1_1type__zero_3_01_t[_n]_4_1acc2337f0f71bbd752641f9676ab1cf4b)`() const` | 

## Members

#### `public array_t `[`data`](#structstdex_1_1type__zero_3_01_t[_n]_4_1aa101b7ad1f84bb1552ac5c0ef38324e0) {#structstdex_1_1type__zero_3_01_t[_n]_4_1aa101b7ad1f84bb1552ac5c0ef38324e0}

#### `public inline  `[`type_zero`](#structstdex_1_1type__zero_3_01_t[_n]_4_1a2cef47c9054b8856e5b4bd6a9754bdd4)`()` {#structstdex_1_1type__zero_3_01_t[_n]_4_1a2cef47c9054b8856e5b4bd6a9754bdd4}

#### `public inline T & `[`operator[]`](#structstdex_1_1type__zero_3_01_t[_n]_4_1a808da34a870764e8c743170d75eddd36)`(int n)` {#structstdex_1_1type__zero_3_01_t[_n]_4_1a808da34a870764e8c743170d75eddd36}

#### `public inline const T & `[`operator[]`](#structstdex_1_1type__zero_3_01_t[_n]_4_1a1fad183e49b2cfdfe56e86563c99a6c6)`(int n) const` {#structstdex_1_1type__zero_3_01_t[_n]_4_1a1fad183e49b2cfdfe56e86563c99a6c6}

#### `public inline T & `[`operator*`](#structstdex_1_1type__zero_3_01_t[_n]_4_1ae18991c1ad0a55ed7edaa6781bfc9561)`()` {#structstdex_1_1type__zero_3_01_t[_n]_4_1ae18991c1ad0a55ed7edaa6781bfc9561}

#### `public inline const T & `[`operator*`](#structstdex_1_1type__zero_3_01_t[_n]_4_1aa997d40bd065b61f0b3109883734092a)`() const` {#structstdex_1_1type__zero_3_01_t[_n]_4_1aa997d40bd065b61f0b3109883734092a}

#### `public inline  `[`operator array_t &`](#structstdex_1_1type__zero_3_01_t[_n]_4_1a24774a39088dafa7f39c961ee074a6dd)`()` {#structstdex_1_1type__zero_3_01_t[_n]_4_1a24774a39088dafa7f39c961ee074a6dd}

#### `public inline  `[`operator const array_t &`](#structstdex_1_1type__zero_3_01_t[_n]_4_1acc2337f0f71bbd752641f9676ab1cf4b)`() const` {#structstdex_1_1type__zero_3_01_t[_n]_4_1acc2337f0f71bbd752641f9676ab1cf4b}

# class `cppproperties::property< ValueT, detail::property_flag::ro >::bind` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`bind`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a1bbd7548df4d00cd59fd9913667e2f02)`(ParentT * parent)` | 
`public inline value_t `[`get`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a373530ae240b2ceddc34cd19133bff42)`() const` | 
`public inline  `[`operator value_t`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a9403a6afd2b4e712dd8022cfe1169086)`() const` | 
`public inline value_t `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a5869ceec1e75e713a3db5e856f2cf704)`(void) const` | 

## Members

#### `public inline  `[`bind`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a1bbd7548df4d00cd59fd9913667e2f02)`(ParentT * parent)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a1bbd7548df4d00cd59fd9913667e2f02}

#### `public inline value_t `[`get`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a373530ae240b2ceddc34cd19133bff42)`() const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a373530ae240b2ceddc34cd19133bff42}

#### `public inline  `[`operator value_t`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a9403a6afd2b4e712dd8022cfe1169086)`() const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a9403a6afd2b4e712dd8022cfe1169086}

#### `public inline value_t `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a5869ceec1e75e713a3db5e856f2cf704)`(void) const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1ro_01_4_1_1bind_1a5869ceec1e75e713a3db5e856f2cf704}

# class `cppproperties::property< ValueT, detail::property_flag::rw >::bind` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`bind`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a47e5cf1ad934bb2ed422b6173c164a68)`(ParentT * parent)` | 
`public inline void `[`set`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1ae847016c6db19a0a05907464e40bdbcc)`(value_t value)` | 
`public inline value_t `[`get`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a6738e5a3415c4dde0e056fdbcbdbad58)`() const` | 
`public inline  `[`operator value_t`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a9a495a962eaed929749165f964952a2a)`() const` | 
`public inline bind & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a320fd6641c1349fd7adace5c1a860f0d)`(bind const &)` | 
`public inline bind & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1ad8e248d26ff63796ebcca437c4142797)`(value_t value)` | 
`public inline value_t `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1aa118eb42e882618c32f229003de0bbda)`(void) const` | 
`public inline void `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a41efc6a5978869e6033cf3b59088553e)`(value_t value)` | 

## Members

#### `public inline  `[`bind`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a47e5cf1ad934bb2ed422b6173c164a68)`(ParentT * parent)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a47e5cf1ad934bb2ed422b6173c164a68}

#### `public inline void `[`set`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1ae847016c6db19a0a05907464e40bdbcc)`(value_t value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1ae847016c6db19a0a05907464e40bdbcc}

#### `public inline value_t `[`get`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a6738e5a3415c4dde0e056fdbcbdbad58)`() const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a6738e5a3415c4dde0e056fdbcbdbad58}

#### `public inline  `[`operator value_t`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a9a495a962eaed929749165f964952a2a)`() const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a9a495a962eaed929749165f964952a2a}

#### `public inline bind & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a320fd6641c1349fd7adace5c1a860f0d)`(bind const &)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a320fd6641c1349fd7adace5c1a860f0d}

#### `public inline bind & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1ad8e248d26ff63796ebcca437c4142797)`(value_t value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1ad8e248d26ff63796ebcca437c4142797}

#### `public inline value_t `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1aa118eb42e882618c32f229003de0bbda)`(void) const` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1aa118eb42e882618c32f229003de0bbda}

#### `public inline void `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a41efc6a5978869e6033cf3b59088553e)`(value_t value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1rw_01_4_1_1bind_1a41efc6a5978869e6033cf3b59088553e}

# class `cppproperties::property< ValueT, detail::property_flag::wo >::bind` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`bind`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1a3117d8b523426f369e531ad0c6dca3fb)`(ParentT * parent)` | 
`public inline void `[`set`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1a7b74c1ee983b5b9da9ae2a8114d2b271)`(value_t value)` | 
`public inline bind & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1ad9253953b9da67a447ddd3dac47dc52e)`(bind const &)` | 
`public inline bind & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1a1ef3d12f183a568a8e97bc8aeaaf404b)`(value_t value)` | 
`public inline void `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1ab24e60bc607af40e9cfedf6df3e46568)`(value_t value)` | 

## Members

#### `public inline  `[`bind`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1a3117d8b523426f369e531ad0c6dca3fb)`(ParentT * parent)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1a3117d8b523426f369e531ad0c6dca3fb}

#### `public inline void `[`set`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1a7b74c1ee983b5b9da9ae2a8114d2b271)`(value_t value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1a7b74c1ee983b5b9da9ae2a8114d2b271}

#### `public inline bind & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1ad9253953b9da67a447ddd3dac47dc52e)`(bind const &)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1ad9253953b9da67a447ddd3dac47dc52e}

#### `public inline bind & `[`operator=`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1a1ef3d12f183a568a8e97bc8aeaaf404b)`(value_t value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1a1ef3d12f183a568a8e97bc8aeaaf404b}

#### `public inline void `[`operator()`](#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1ab24e60bc607af40e9cfedf6df3e46568)`(value_t value)` {#classcppproperties_1_1property_3_01_value_t_00_01detail_1_1property__flag_1_1wo_01_4_1_1bind_1ab24e60bc607af40e9cfedf6df3e46568}

# class `phevents::phevent::bind` {#classphevents_1_1phevent_1_1bind}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`bind`](#classphevents_1_1phevent_1_1bind_1a40588608d111b28b9b09ab43f1dc944e)`(ParentT * parent)` | 
`public inline void `[`add`](#classphevents_1_1phevent_1_1bind_1ace68a862ebc3c939bdb29edff5151069)`(value_t value)` | 
`public inline void `[`remove`](#classphevents_1_1phevent_1_1bind_1a6a7678c003adef5303f6a4c91ccce03a)`(value_t value)` | 
`public inline void `[`operator+=`](#classphevents_1_1phevent_1_1bind_1a01d141ac0e596a8732b21a7593fd5490)`(value_t value)` | 
`public inline void `[`operator-=`](#classphevents_1_1phevent_1_1bind_1a5cc7d0c2b847823e8c8a7897cebdb050)`(value_t value)` | 

## Members

#### `public inline  `[`bind`](#classphevents_1_1phevent_1_1bind_1a40588608d111b28b9b09ab43f1dc944e)`(ParentT * parent)` {#classphevents_1_1phevent_1_1bind_1a40588608d111b28b9b09ab43f1dc944e}

#### `public inline void `[`add`](#classphevents_1_1phevent_1_1bind_1ace68a862ebc3c939bdb29edff5151069)`(value_t value)` {#classphevents_1_1phevent_1_1bind_1ace68a862ebc3c939bdb29edff5151069}

#### `public inline void `[`remove`](#classphevents_1_1phevent_1_1bind_1a6a7678c003adef5303f6a4c91ccce03a)`(value_t value)` {#classphevents_1_1phevent_1_1bind_1a6a7678c003adef5303f6a4c91ccce03a}

#### `public inline void `[`operator+=`](#classphevents_1_1phevent_1_1bind_1a01d141ac0e596a8732b21a7593fd5490)`(value_t value)` {#classphevents_1_1phevent_1_1bind_1a01d141ac0e596a8732b21a7593fd5490}

#### `public inline void `[`operator-=`](#classphevents_1_1phevent_1_1bind_1a5cc7d0c2b847823e8c8a7897cebdb050)`(value_t value)` {#classphevents_1_1phevent_1_1bind_1a5cc7d0c2b847823e8c8a7897cebdb050}

# class `phevents::phevent::callback_container` {#classphevents_1_1phevent_1_1callback__container}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public template<class Param1T,class Param2T,class Param3T>`  <br/>`inline  `[`callback_container`](#classphevents_1_1phevent_1_1callback__container_1adc2d72ba88c7ce8d4e9b027b34316a63)`(int(*)(Param1T, Param2T, Param3T) callback)` | 
`public template<class Param1T,class Param2T,class Param3T>`  <br/>`inline void `[`init`](#classphevents_1_1phevent_1_1callback__container_1a5a67c1f8a88862b406893cd3f08793d5)`()` | 
`public inline int `[`operator()`](#classphevents_1_1phevent_1_1callback__container_1af2b67ab0591a9cea6e1291ef6716de8a)`(PtWidget_t * p1,void * p2,PtCallbackInfo_t * p3) const` | 
`public inline bool `[`operator<`](#classphevents_1_1phevent_1_1callback__container_1ae3fe12751e68f9d8c9cbd23fa7e2fe0d)`(const callback_container & rhs) const` | 

## Members

#### `public template<class Param1T,class Param2T,class Param3T>`  <br/>`inline  `[`callback_container`](#classphevents_1_1phevent_1_1callback__container_1adc2d72ba88c7ce8d4e9b027b34316a63)`(int(*)(Param1T, Param2T, Param3T) callback)` {#classphevents_1_1phevent_1_1callback__container_1adc2d72ba88c7ce8d4e9b027b34316a63}

#### `public template<class Param1T,class Param2T,class Param3T>`  <br/>`inline void `[`init`](#classphevents_1_1phevent_1_1callback__container_1a5a67c1f8a88862b406893cd3f08793d5)`()` {#classphevents_1_1phevent_1_1callback__container_1a5a67c1f8a88862b406893cd3f08793d5}

#### `public inline int `[`operator()`](#classphevents_1_1phevent_1_1callback__container_1af2b67ab0591a9cea6e1291ef6716de8a)`(PtWidget_t * p1,void * p2,PtCallbackInfo_t * p3) const` {#classphevents_1_1phevent_1_1callback__container_1af2b67ab0591a9cea6e1291ef6716de8a}

#### `public inline bool `[`operator<`](#classphevents_1_1phevent_1_1callback__container_1ae3fe12751e68f9d8c9cbd23fa7e2fe0d)`(const callback_container & rhs) const` {#classphevents_1_1phevent_1_1callback__container_1ae3fe12751e68f9d8c9cbd23fa7e2fe0d}

# class `phevents::phevent::ph_callback_t::cb_with_data` {#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`cb_with_data`](#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data_1ac5880f4654d37e0da9229441917052f0)`(callback_container cb,void * dt)` | 
`public inline int `[`operator()`](#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data_1a4bb5f3d9896828f5327fc6201c0e3583)`(PtWidget_t * p1,PtCallbackInfo_t * p3) const` | 
`public inline bool `[`operator<`](#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data_1a69428ada827110218b261be7be6e71a0)`(const cb_with_data & rhs) const` | 

## Members

#### `public inline  `[`cb_with_data`](#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data_1ac5880f4654d37e0da9229441917052f0)`(callback_container cb,void * dt)` {#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data_1ac5880f4654d37e0da9229441917052f0}

#### `public inline int `[`operator()`](#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data_1a4bb5f3d9896828f5327fc6201c0e3583)`(PtWidget_t * p1,PtCallbackInfo_t * p3) const` {#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data_1a4bb5f3d9896828f5327fc6201c0e3583}

#### `public inline bool `[`operator<`](#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data_1a69428ada827110218b261be7be6e71a0)`(const cb_with_data & rhs) const` {#classphevents_1_1phevent_1_1ph__callback__t_1_1cb__with__data_1a69428ada827110218b261be7be6e71a0}

# class `nullptr_t` {#classnullptr__t}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`nullptr_t`](#classnullptr__t_1a08684df054c0beb6acd14771d8ac8a07)`()` | 
`public inline  `[`nullptr_t`](#classnullptr__t_1a224d9118ab330ed48cfb9a804716f07e)`(int _nat::*)` | 
`public template<class T>`  <br/>`inline  `[`operator T*`](#classnullptr__t_1a4a43f40c1672fc0de4c148de15269a36)`() const` | 
`public template<typename T>`  <br/>`inline bool `[`operator==`](#classnullptr__t_1a5d8ec8fe113739354fc00e9c681e1441)`(T * val)` | 
`public template<typename T>`  <br/>`inline bool `[`operator!=`](#classnullptr__t_1acd3f71cde244a1aa63d76efda8d3f5fa)`(T * val)` | 
`public template<typename T>`  <br/>`inline bool `[`operator<`](#classnullptr__t_1a77e352f10b7dc034e23a7e3257db9e11)`(T * val)` | 
`public template<typename T>`  <br/>`inline bool `[`operator<=`](#classnullptr__t_1a8f2b75d100be5dae2be5046392a8cd91)`(T * val)` | 
`public template<typename T>`  <br/>`inline bool `[`operator>`](#classnullptr__t_1a1f667ff8e66586337c7bd36d7c57230a)`(T * val)` | 
`public template<typename T>`  <br/>`inline bool `[`operator>=`](#classnullptr__t_1ac2403d51e15713a5c54a3d8d70d2702c)`(T * val)` | 

## Members

#### `public inline  `[`nullptr_t`](#classnullptr__t_1a08684df054c0beb6acd14771d8ac8a07)`()` {#classnullptr__t_1a08684df054c0beb6acd14771d8ac8a07}

#### `public inline  `[`nullptr_t`](#classnullptr__t_1a224d9118ab330ed48cfb9a804716f07e)`(int _nat::*)` {#classnullptr__t_1a224d9118ab330ed48cfb9a804716f07e}

#### `public template<class T>`  <br/>`inline  `[`operator T*`](#classnullptr__t_1a4a43f40c1672fc0de4c148de15269a36)`() const` {#classnullptr__t_1a4a43f40c1672fc0de4c148de15269a36}

#### `public template<typename T>`  <br/>`inline bool `[`operator==`](#classnullptr__t_1a5d8ec8fe113739354fc00e9c681e1441)`(T * val)` {#classnullptr__t_1a5d8ec8fe113739354fc00e9c681e1441}

#### `public template<typename T>`  <br/>`inline bool `[`operator!=`](#classnullptr__t_1acd3f71cde244a1aa63d76efda8d3f5fa)`(T * val)` {#classnullptr__t_1acd3f71cde244a1aa63d76efda8d3f5fa}

#### `public template<typename T>`  <br/>`inline bool `[`operator<`](#classnullptr__t_1a77e352f10b7dc034e23a7e3257db9e11)`(T * val)` {#classnullptr__t_1a77e352f10b7dc034e23a7e3257db9e11}

#### `public template<typename T>`  <br/>`inline bool `[`operator<=`](#classnullptr__t_1a8f2b75d100be5dae2be5046392a8cd91)`(T * val)` {#classnullptr__t_1a8f2b75d100be5dae2be5046392a8cd91}

#### `public template<typename T>`  <br/>`inline bool `[`operator>`](#classnullptr__t_1a1f667ff8e66586337c7bd36d7c57230a)`(T * val)` {#classnullptr__t_1a1f667ff8e66586337c7bd36d7c57230a}

#### `public template<typename T>`  <br/>`inline bool `[`operator>=`](#classnullptr__t_1ac2403d51e15713a5c54a3d8d70d2702c)`(T * val)` {#classnullptr__t_1ac2403d51e15713a5c54a3d8d70d2702c}

# class `phevents::phevent::ph_callback_t` {#classphevents_1_1phevent_1_1ph__callback__t}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`ph_callback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a97d3cf0768ca06c8a761de3d4d5f3766)`(const PtCallback_t & callback)` | 
`public template<class Param1T,class Param2T,class Param3T>`  <br/>`inline  `[`ph_callback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a7d4ec956f1154eaf02a5a00605bfe34d)`(int(*)(Param1T, Param2T, Param3T) value)` | 
`public template<class Param1T,class Param2T,class Param3T>`  <br/>`inline  `[`ph_callback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a6282061af48a6caf11d4f4ec9850f55a)`(int(*)(Param1T, Param2T, Param3T) value,Param2T & data)` | 
`public inline  `[`~ph_callback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a98df87ce9dbfe0b9287301af6dfb7653)`()` | 
`public inline  `[`operator PtCallback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a122687de210b04cc63bcdf17b4bf84a9)`() const` | 

## Members

#### `public inline  `[`ph_callback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a97d3cf0768ca06c8a761de3d4d5f3766)`(const PtCallback_t & callback)` {#classphevents_1_1phevent_1_1ph__callback__t_1a97d3cf0768ca06c8a761de3d4d5f3766}

#### `public template<class Param1T,class Param2T,class Param3T>`  <br/>`inline  `[`ph_callback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a7d4ec956f1154eaf02a5a00605bfe34d)`(int(*)(Param1T, Param2T, Param3T) value)` {#classphevents_1_1phevent_1_1ph__callback__t_1a7d4ec956f1154eaf02a5a00605bfe34d}

#### `public template<class Param1T,class Param2T,class Param3T>`  <br/>`inline  `[`ph_callback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a6282061af48a6caf11d4f4ec9850f55a)`(int(*)(Param1T, Param2T, Param3T) value,Param2T & data)` {#classphevents_1_1phevent_1_1ph__callback__t_1a6282061af48a6caf11d4f4ec9850f55a}

#### `public inline  `[`~ph_callback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a98df87ce9dbfe0b9287301af6dfb7653)`()` {#classphevents_1_1phevent_1_1ph__callback__t_1a98df87ce9dbfe0b9287301af6dfb7653}

#### `public inline  `[`operator PtCallback_t`](#classphevents_1_1phevent_1_1ph__callback__t_1a122687de210b04cc63bcdf17b4bf84a9)`() const` {#classphevents_1_1phevent_1_1ph__callback__t_1a122687de210b04cc63bcdf17b4bf84a9}

# class `PhWidgets::Widget::phwidgets_event` {#class_ph_widgets_1_1_widget_1_1phwidgets__event}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline  `[`phwidgets_event`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1af8f3139e4048cdb87937a29d0e2483e1)`(ParentT * parent)` | 
`public inline void `[`add`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1ac493cedf0c47cee21e3981fbb16ae535)`(`[`value_t`](#classphevents_1_1phevent_1_1ph__callback__t)` value)` | 
`public inline void `[`remove`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1a2d03a32dae3046b4696e067471b0c67b)`(`[`value_t`](#classphevents_1_1phevent_1_1ph__callback__t)` value)` | 
`public inline void `[`operator+=`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1aaa845ea28fd7414474a6dabee0536c28)`(`[`value_t`](#classphevents_1_1phevent_1_1ph__callback__t)` value)` | 
`public inline void `[`operator-=`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1a017afd35a5554e0331fbfc396e9c3461)`(`[`value_t`](#classphevents_1_1phevent_1_1ph__callback__t)` value)` | 

## Members

#### `public inline  `[`phwidgets_event`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1af8f3139e4048cdb87937a29d0e2483e1)`(ParentT * parent)` {#class_ph_widgets_1_1_widget_1_1phwidgets__event_1af8f3139e4048cdb87937a29d0e2483e1}

#### `public inline void `[`add`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1ac493cedf0c47cee21e3981fbb16ae535)`(`[`value_t`](#classphevents_1_1phevent_1_1ph__callback__t)` value)` {#class_ph_widgets_1_1_widget_1_1phwidgets__event_1ac493cedf0c47cee21e3981fbb16ae535}

#### `public inline void `[`remove`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1a2d03a32dae3046b4696e067471b0c67b)`(`[`value_t`](#classphevents_1_1phevent_1_1ph__callback__t)` value)` {#class_ph_widgets_1_1_widget_1_1phwidgets__event_1a2d03a32dae3046b4696e067471b0c67b}

#### `public inline void `[`operator+=`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1aaa845ea28fd7414474a6dabee0536c28)`(`[`value_t`](#classphevents_1_1phevent_1_1ph__callback__t)` value)` {#class_ph_widgets_1_1_widget_1_1phwidgets__event_1aaa845ea28fd7414474a6dabee0536c28}

#### `public inline void `[`operator-=`](#class_ph_widgets_1_1_widget_1_1phwidgets__event_1a017afd35a5554e0331fbfc396e9c3461)`(`[`value_t`](#classphevents_1_1phevent_1_1ph__callback__t)` value)` {#class_ph_widgets_1_1_widget_1_1phwidgets__event_1a017afd35a5554e0331fbfc396e9c3461}

# struct `nullptr_t::_nat` {#structnullptr__t_1_1__nat}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public int `[`_for_bool_`](#structnullptr__t_1_1__nat_1ac476af607b7f943b2b7ddf73cde1b4ee) | 

## Members

#### `public int `[`_for_bool_`](#structnullptr__t_1_1__nat_1ac476af607b7f943b2b7ddf73cde1b4ee) {#structnullptr__t_1_1__nat_1ac476af607b7f943b2b7ddf73cde1b4ee}

# struct `PhWidgets::detail::def_help::Define::Alloc` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_alloc}

```
struct PhWidgets::detail::def_help::Define::Alloc
  : public PhWidgets::detail::def_orig::Alloc< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgArea` {#struct_ph_widgets_1_1_widget_1_1_arg_area}

```
struct PhWidgets::Widget::ArgArea
  : public PhWidgets::Widget::ThisArgs::ArgArea
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgArea` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_area}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs::ArgBool` {#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_bool}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::OnOffButton::ThisArgs::ArgBool` {#struct_ph_widgets_1_1_on_off_button_1_1_this_args_1_1_arg_bool}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::OnOffButton::ArgBool` {#struct_ph_widgets_1_1_on_off_button_1_1_arg_bool}

```
struct PhWidgets::OnOffButton::ArgBool
  : public PhWidgets::OnOffButton::ThisArgs::ArgBool
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisArgs::ArgChar` {#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgChar` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgChar` {#struct_ph_widgets_1_1_label_1_1_arg_char}

```
struct PhWidgets::Label::ArgChar
  : public PhWidgets::Widget::ArgumentsEx< Basic::ArgChar >
  : public PhWidgets::Label::ThisArgs::ArgChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ArgChar` {#struct_ph_widgets_1_1_basic_1_1_arg_char}

```
struct PhWidgets::Basic::ArgChar
  : public PhWidgets::Basic::ThisArgs::ArgChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgColor` {#struct_ph_widgets_1_1_label_1_1_arg_color}

```
struct PhWidgets::Label::ArgColor
  : public PhWidgets::Widget::ArgumentsEx< Basic::ArgColor >
  : public PhWidgets::Label::ThisArgs::ArgColor
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgColor` {#struct_ph_widgets_1_1_widget_1_1_arg_color}

```
struct PhWidgets::Widget::ArgColor
  : public PhWidgets::Widget::ThisArgs::ArgColor
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Button::ThisArgs::ArgColor` {#struct_ph_widgets_1_1_button_1_1_this_args_1_1_arg_color}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Button::ArgColor` {#struct_ph_widgets_1_1_button_1_1_arg_color}

```
struct PhWidgets::Button::ArgColor
  : public ArgumentsEx< Label::ArgColor >
  : public PhWidgets::Button::ThisArgs::ArgColor
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisArgs::ArgColor` {#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_color}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::ToggleButton::ThisArgs::ArgColor` {#struct_ph_widgets_1_1_toggle_button_1_1_this_args_1_1_arg_color}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ArgColor` {#struct_ph_widgets_1_1_basic_1_1_arg_color}

```
struct PhWidgets::Basic::ArgColor
  : public PhWidgets::Widget::ArgumentsEx< Widget::ArgColor >
  : public PhWidgets::Basic::ThisArgs::ArgColor
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::ToggleButton::ArgColor` {#struct_ph_widgets_1_1_toggle_button_1_1_arg_color}

```
struct PhWidgets::ToggleButton::ArgColor
  : public ArgumentsEx< Button::ArgColor >
  : public PhWidgets::ToggleButton::ThisArgs::ArgColor
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgColor` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_color}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgColor` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_color}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Text::ThisArgs::ArgComplex` {#struct_ph_widgets_1_1_text_1_1_this_args_1_1_arg_complex}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Text::ArgComplex` {#struct_ph_widgets_1_1_text_1_1_arg_complex}

```
struct PhWidgets::Text::ArgComplex
  : public PhWidgets::Text::ThisArgs::ArgComplex
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgDim` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_dim}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgDim` {#struct_ph_widgets_1_1_widget_1_1_arg_dim}

```
struct PhWidgets::Widget::ArgDim
  : public PhWidgets::Widget::ThisArgs::ArgDim
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::ThisArgs::ArgDoubleP` {#struct_ph_widgets_1_1_numeric_float_1_1_this_args_1_1_arg_double_p}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::ArgDoubleP` {#struct_ph_widgets_1_1_numeric_float_1_1_arg_double_p}

```
struct PhWidgets::NumericFloat::ArgDoubleP
  : public PhWidgets::NumericFloat::ThisArgs::ArgDoubleP
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs::ArgInt` {#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_int}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgInt` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_int}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgInt` {#struct_ph_widgets_1_1_label_1_1_arg_int}

```
struct PhWidgets::Label::ArgInt
  : public PhWidgets::Label::ThisArgs::ArgInt
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::ThisArgs::ArgInt` {#struct_ph_widgets_1_1_numeric_float_1_1_this_args_1_1_arg_int}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ArgInt` {#struct_ph_widgets_1_1_container_1_1_arg_int}

```
struct PhWidgets::Container::ArgInt
  : public PhWidgets::Container::ThisArgs::ArgInt
  : public PhWidgets::Container::ThisArgs::ArgBool
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::ArgInt` {#struct_ph_widgets_1_1_numeric_float_1_1_arg_int}

```
struct PhWidgets::NumericFloat::ArgInt
  : public PhWidgets::NumericFloat::ThisArgs::ArgInt
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericInteger::ThisArgs::ArgInt` {#struct_ph_widgets_1_1_numeric_integer_1_1_this_args_1_1_arg_int}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericInteger::ArgInt` {#struct_ph_widgets_1_1_numeric_integer_1_1_arg_int}

```
struct PhWidgets::NumericInteger::ArgInt
  : public PhWidgets::NumericInteger::ThisArgs::ArgInt
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgLong` {#struct_ph_widgets_1_1_widget_1_1_arg_long}

```
struct PhWidgets::Widget::ArgLong
  : public PhWidgets::Widget::ThisArgs::ArgLong
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs::ArgLong` {#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_long}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ArgLong` {#struct_ph_widgets_1_1_container_1_1_arg_long}

```
struct PhWidgets::Container::ArgLong
  : public ArgumentsEx< Basic::ArgLong >
  : public PhWidgets::Container::ThisArgs::ArgLong
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgLong` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_long}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ArgPattern` {#struct_ph_widgets_1_1_basic_1_1_arg_pattern}

```
struct PhWidgets::Basic::ArgPattern
  : public PhWidgets::Basic::ThisArgs::ArgPattern
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisArgs::ArgPattern` {#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_pattern}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisArgs::ArgPChar` {#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_p_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgPChar` {#struct_ph_widgets_1_1_widget_1_1_arg_p_char}

```
struct PhWidgets::Widget::ArgPChar
  : public PhWidgets::Widget::ThisArgs::ArgPChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgPChar` {#struct_ph_widgets_1_1_label_1_1_arg_p_char}

```
struct PhWidgets::Label::ArgPChar
  : public PhWidgets::Widget::ArgumentsEx< Basic::ArgPChar >
  : public PhWidgets::Label::ThisArgs::ArgPChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ArgPChar` {#struct_ph_widgets_1_1_basic_1_1_arg_p_char}

```
struct PhWidgets::Basic::ArgPChar
  : public PhWidgets::Widget::ArgumentsEx< Widget::ArgPChar >
  : public PhWidgets::Basic::ThisArgs::ArgPChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Numeric::ThisArgs::ArgPChar` {#struct_ph_widgets_1_1_numeric_1_1_this_args_1_1_arg_p_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Numeric::ArgPChar` {#struct_ph_widgets_1_1_numeric_1_1_arg_p_char}

```
struct PhWidgets::Numeric::ArgPChar
  : public ArgumentsEx< Compound::ArgPChar >
  : public PhWidgets::Numeric::ThisArgs::ArgPChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs::ArgPChar` {#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ArgPChar` {#struct_ph_widgets_1_1_container_1_1_arg_p_char}

```
struct PhWidgets::Container::ArgPChar
  : public ArgumentsEx< Basic::ArgPChar >
  : public PhWidgets::Container::ThisArgs::ArgPChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgPChar` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_p_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgPChar` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgPCursorDef` {#struct_ph_widgets_1_1_widget_1_1_arg_p_cursor_def}

```
struct PhWidgets::Widget::ArgPCursorDef
  : public PhWidgets::Widget::ThisArgs::ArgPCursorDef
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgPCursorDef` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_cursor_def}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs::ArgPFillLayoutInfo` {#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_fill_layout_info}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ArgPFillLayoutInfo` {#struct_ph_widgets_1_1_container_1_1_arg_p_fill_layout_info}

```
struct PhWidgets::Container::ArgPFillLayoutInfo
  : public PhWidgets::Container::ThisArgs::ArgPFillLayoutInfo
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgPGridLayoutData` {#struct_ph_widgets_1_1_widget_1_1_arg_p_grid_layout_data}

```
struct PhWidgets::Widget::ArgPGridLayoutData
  : public PhWidgets::Widget::ThisArgs::ArgPGridLayoutData
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgPGridLayoutData` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_grid_layout_data}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs::ArgPGridLayoutInfo` {#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_grid_layout_info}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ArgPGridLayoutInfo` {#struct_ph_widgets_1_1_container_1_1_arg_p_grid_layout_info}

```
struct PhWidgets::Container::ArgPGridLayoutInfo
  : public PhWidgets::Container::ThisArgs::ArgPGridLayoutInfo
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgPImage` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_p_image}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgPImage` {#struct_ph_widgets_1_1_label_1_1_arg_p_image}

```
struct PhWidgets::Label::ArgPImage
  : public PhWidgets::Label::ThisArgs::ArgPImage
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Button::ThisArgs::ArgPImage` {#struct_ph_widgets_1_1_button_1_1_this_args_1_1_arg_p_image}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Button::ArgPImage` {#struct_ph_widgets_1_1_button_1_1_arg_p_image}

```
struct PhWidgets::Button::ArgPImage
  : public ArgumentsEx< Label::ArgPImage >
  : public PhWidgets::Button::ThisArgs::ArgPImage
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs::ArgPLayoutDefinition` {#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_layout_definition}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ArgPLayoutDefinition` {#struct_ph_widgets_1_1_container_1_1_arg_p_layout_definition}

```
struct PhWidgets::Container::ArgPLayoutDefinition
  : public PhWidgets::Container::ThisArgs::ArgPLayoutDefinition
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgPoint` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_point}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgPoint` {#struct_ph_widgets_1_1_widget_1_1_arg_point}

```
struct PhWidgets::Widget::ArgPoint
  : public PhWidgets::Widget::ThisArgs::ArgPoint
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgPRowLayoutData` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_row_layout_data}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgPRowLayoutData` {#struct_ph_widgets_1_1_widget_1_1_arg_p_row_layout_data}

```
struct PhWidgets::Widget::ArgPRowLayoutData
  : public PhWidgets::Widget::ThisArgs::ArgPRowLayoutData
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs::ArgPRowLayoutInfo` {#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_row_layout_info}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ArgPRowLayoutInfo` {#struct_ph_widgets_1_1_container_1_1_arg_p_row_layout_info}

```
struct PhWidgets::Container::ArgPRowLayoutInfo
  : public PhWidgets::Container::ThisArgs::ArgPRowLayoutInfo
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgPVoid` {#struct_ph_widgets_1_1_widget_1_1_arg_p_void}

```
struct PhWidgets::Widget::ArgPVoid
  : public PhWidgets::Widget::ThisArgs::ArgPVoid
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs::ArgPVoid` {#struct_ph_widgets_1_1_container_1_1_this_args_1_1_arg_p_void}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ArgPVoid` {#struct_ph_widgets_1_1_container_1_1_arg_p_void}

```
struct PhWidgets::Container::ArgPVoid
  : public ArgumentsEx< Basic::ArgPVoid >
  : public PhWidgets::Container::ThisArgs::ArgPVoid
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Timer::ArgPVoid` {#struct_ph_widgets_1_1_timer_1_1_arg_p_void}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgPVoid` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_p_void}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgPWidget` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_p_widget}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgPWidget` {#struct_ph_widgets_1_1_label_1_1_arg_p_widget}

```
struct PhWidgets::Label::ArgPWidget
  : public PhWidgets::Label::ThisArgs::ArgPWidget
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgRect` {#struct_ph_widgets_1_1_widget_1_1_arg_rect}

```
struct PhWidgets::Widget::ArgRect
  : public PhWidgets::Widget::ThisArgs::ArgRect
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgRect` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_rect}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgShort` {#struct_ph_widgets_1_1_label_1_1_arg_short}

```
struct PhWidgets::Label::ArgShort
  : public PhWidgets::Label::ThisArgs::ArgShort
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgShort` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_short}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgSignedShort` {#struct_ph_widgets_1_1_label_1_1_arg_signed_short}

```
struct PhWidgets::Label::ArgSignedShort
  : public PhWidgets::Label::ThisArgs::ArgSignedShort
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgSignedShort` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_signed_short}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Compound::Arguments` {#struct_ph_widgets_1_1_compound_1_1_arguments}

```
struct PhWidgets::Compound::Arguments
  : public PhWidgets::Container::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::Arguments` {#struct_ph_widgets_1_1_widget_1_1_arguments}

```
struct PhWidgets::Widget::Arguments
  : public PhWidgets::Widget::ArgArea
  : public PhWidgets::Widget::ArgColor
  : public PhWidgets::Widget::ArgLong
  : public PhWidgets::Widget::ArgPChar
  : public PhWidgets::Widget::ArgPCursorDef
  : public PhWidgets::Widget::ArgPGridLayoutData
  : public PhWidgets::Widget::ArgPoint
  : public PhWidgets::Widget::ArgPRowLayoutData
  : public PhWidgets::Widget::ArgPVoid
  : public PhWidgets::Widget::ArgRect
  : public PhWidgets::Widget::ArgUnsigned
  : public PhWidgets::Widget::ArgUnsignedLong
  : public PhWidgets::Widget::ArgUnsignedShort
  : public PhWidgets::Widget::ArgDim
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::Arguments` {#struct_ph_widgets_1_1_label_1_1_arguments}

```
struct PhWidgets::Label::Arguments
  : public PhWidgets::Label::ArgPChar
  : public PhWidgets::Label::ArgColor
  : public PhWidgets::Label::ArgShort
  : public PhWidgets::Label::ArgUnsignedShort
  : public PhWidgets::Label::ArgSignedShort
  : public PhWidgets::Label::ArgUnsignedChar
  : public PhWidgets::Label::ArgPWidget
  : public PhWidgets::Label::ArgChar
  : public PhWidgets::Label::ArgPImage
  : public PhWidgets::Label::ArgInt
  : public PhWidgets::Basic::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::Arguments` {#struct_ph_widgets_1_1_basic_1_1_arguments}

```
struct PhWidgets::Basic::Arguments
  : public PhWidgets::Basic::ArgUnsignedShort
  : public PhWidgets::Basic::ArgUnsignedLong
  : public PhWidgets::Basic::ArgColor
  : public PhWidgets::Basic::ArgChar
  : public PhWidgets::Basic::ArgPattern
  : public PhWidgets::Basic::ArgUnsignedChar
  : public PhWidgets::Basic::ArgPChar
  : public PhWidgets::Widget::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Numeric::Arguments` {#struct_ph_widgets_1_1_numeric_1_1_arguments}

```
struct PhWidgets::Numeric::Arguments
  : public PhWidgets::Numeric::ArgUnsignedShort
  : public PhWidgets::Numeric::ArgPChar
  : public PhWidgets::Compound::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::Arguments` {#struct_ph_widgets_1_1_numeric_float_1_1_arguments}

```
struct PhWidgets::NumericFloat::Arguments
  : public PhWidgets::NumericFloat::ArgInt
  : public PhWidgets::NumericFloat::ArgDoubleP
  : public PhWidgets::Numeric::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericInteger::Arguments` {#struct_ph_widgets_1_1_numeric_integer_1_1_arguments}

```
struct PhWidgets::NumericInteger::Arguments
  : public PhWidgets::NumericInteger::ArgInt
  : public PhWidgets::Numeric::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::Arguments` {#struct_ph_widgets_1_1_container_1_1_arguments}

```
struct PhWidgets::Container::Arguments
  : public PhWidgets::Container::ArgLong
  : public PhWidgets::Container::ArgInt
  : public PhWidgets::Container::ArgPFillLayoutInfo
  : public PhWidgets::Container::ArgPGridLayoutInfo
  : public PhWidgets::Container::ArgPLayoutDefinition
  : public PhWidgets::Container::ArgPVoid
  : public PhWidgets::Container::ArgPRowLayoutInfo
  : public PhWidgets::Container::ArgPChar
  : public PhWidgets::Basic::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Text::Arguments` {#struct_ph_widgets_1_1_text_1_1_arguments}

```
struct PhWidgets::Text::Arguments
  : public PhWidgets::Text::ArgComplex
  : public PhWidgets::Label::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::OnOffButton::Arguments` {#struct_ph_widgets_1_1_on_off_button_1_1_arguments}

```
struct PhWidgets::OnOffButton::Arguments
  : public PhWidgets::Button::Arguments
  : public PhWidgets::OnOffButton::ArgBool
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Timer::Arguments` {#struct_ph_widgets_1_1_timer_1_1_arguments}

```
struct PhWidgets::Timer::Arguments
  : public PhWidgets::Timer::ArgUnsignedLong
  : public PhWidgets::Widget::ArgLong
  : public PhWidgets::Timer::ArgPVoid
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Button::Arguments` {#struct_ph_widgets_1_1_button_1_1_arguments}

```
struct PhWidgets::Button::Arguments
  : public PhWidgets::Button::ArgColor
  : public PhWidgets::Button::ArgUnsignedChar
  : public PhWidgets::Button::ArgPImage
  : public PhWidgets::Label::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::ToggleButton::Arguments` {#struct_ph_widgets_1_1_toggle_button_1_1_arguments}

```
struct PhWidgets::ToggleButton::Arguments
  : public PhWidgets::ToggleButton::ArgColor
  : public PhWidgets::ToggleButton::ArgUnsignedChar
  : public PhWidgets::Button::Arguments
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgumentsEx` {#struct_ph_widgets_1_1_widget_1_1_arguments_ex}

```
struct PhWidgets::Widget::ArgumentsEx
  : public ParentArgs
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgUnsigned` {#struct_ph_widgets_1_1_widget_1_1_arg_unsigned}

```
struct PhWidgets::Widget::ArgUnsigned
  : public PhWidgets::Widget::ThisArgs::ArgUnsigned
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgUnsigned` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_unsigned}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisArgs::ArgUnsignedChar` {#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_unsigned_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgUnsignedChar` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_unsigned_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ArgUnsignedChar` {#struct_ph_widgets_1_1_basic_1_1_arg_unsigned_char}

```
struct PhWidgets::Basic::ArgUnsignedChar
  : public PhWidgets::Basic::ThisArgs::ArgUnsignedChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgUnsignedChar` {#struct_ph_widgets_1_1_label_1_1_arg_unsigned_char}

```
struct PhWidgets::Label::ArgUnsignedChar
  : public PhWidgets::Widget::ArgumentsEx< Basic::ArgUnsignedChar >
  : public PhWidgets::Label::ThisArgs::ArgUnsignedChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Button::ThisArgs::ArgUnsignedChar` {#struct_ph_widgets_1_1_button_1_1_this_args_1_1_arg_unsigned_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Button::ArgUnsignedChar` {#struct_ph_widgets_1_1_button_1_1_arg_unsigned_char}

```
struct PhWidgets::Button::ArgUnsignedChar
  : public ArgumentsEx< Label::ArgUnsignedChar >
  : public PhWidgets::Button::ThisArgs::ArgUnsignedChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::ToggleButton::ThisArgs::ArgUnsignedChar` {#struct_ph_widgets_1_1_toggle_button_1_1_this_args_1_1_arg_unsigned_char}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::ToggleButton::ArgUnsignedChar` {#struct_ph_widgets_1_1_toggle_button_1_1_arg_unsigned_char}

```
struct PhWidgets::ToggleButton::ArgUnsignedChar
  : public ArgumentsEx< Button::ArgUnsignedChar >
  : public PhWidgets::ToggleButton::ThisArgs::ArgUnsignedChar
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgUnsignedLong` {#struct_ph_widgets_1_1_widget_1_1_arg_unsigned_long}

```
struct PhWidgets::Widget::ArgUnsignedLong
  : public PhWidgets::Widget::ThisArgs::ArgUnsignedLong
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisArgs::ArgUnsignedLong` {#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_unsigned_long}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ArgUnsignedLong` {#struct_ph_widgets_1_1_basic_1_1_arg_unsigned_long}

```
struct PhWidgets::Basic::ArgUnsignedLong
  : public ArgumentsEx< Widget::ArgUnsignedLong >
  : public PhWidgets::Basic::ThisArgs::ArgUnsignedLong
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Timer::ThisArgs::ArgUnsignedLong` {#struct_ph_widgets_1_1_timer_1_1_this_args_1_1_arg_unsigned_long}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Timer::ArgUnsignedLong` {#struct_ph_widgets_1_1_timer_1_1_arg_unsigned_long}

```
struct PhWidgets::Timer::ArgUnsignedLong
  : public PhWidgets::Timer::ThisArgs::ArgUnsignedLong
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgUnsignedLong` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_unsigned_long}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ArgUnsignedShort` {#struct_ph_widgets_1_1_widget_1_1_arg_unsigned_short}

```
struct PhWidgets::Widget::ArgUnsignedShort
  : public PhWidgets::Widget::ThisArgs::ArgUnsignedShort
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ArgUnsignedShort` {#struct_ph_widgets_1_1_label_1_1_arg_unsigned_short}

```
struct PhWidgets::Label::ArgUnsignedShort
  : public PhWidgets::Widget::ArgumentsEx< Basic::ArgUnsignedShort >
  : public PhWidgets::Label::ThisArgs::ArgUnsignedShort
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisArgs::ArgUnsignedShort` {#struct_ph_widgets_1_1_basic_1_1_this_args_1_1_arg_unsigned_short}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Numeric::ThisArgs::ArgUnsignedShort` {#struct_ph_widgets_1_1_numeric_1_1_this_args_1_1_arg_unsigned_short}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Numeric::ArgUnsignedShort` {#struct_ph_widgets_1_1_numeric_1_1_arg_unsigned_short}

```
struct PhWidgets::Numeric::ArgUnsignedShort
  : public ArgumentsEx< Compound::ArgUnsignedShort >
  : public PhWidgets::Numeric::ThisArgs::ArgUnsignedShort
  : public PhWidgets::Numeric::ThisArgs::ArgUnsignedShortFlag
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ArgUnsignedShort` {#struct_ph_widgets_1_1_basic_1_1_arg_unsigned_short}

```
struct PhWidgets::Basic::ArgUnsignedShort
  : public PhWidgets::Widget::ArgumentsEx< Widget::ArgUnsignedShort >
  : public PhWidgets::Basic::ThisArgs::ArgUnsignedShort
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs::ArgUnsignedShort` {#struct_ph_widgets_1_1_widget_1_1_this_args_1_1_arg_unsigned_short}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs::ArgUnsignedShort` {#struct_ph_widgets_1_1_label_1_1_this_args_1_1_arg_unsigned_short}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Numeric::ThisArgs::ArgUnsignedShortFlag` {#struct_ph_widgets_1_1_numeric_1_1_this_args_1_1_arg_unsigned_short_flag}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Array` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_array}

```
struct PhWidgets::detail::def_help::Define::Array
  : public PhWidgets::detail::def_orig::Array< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Boolean` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_boolean}

```
struct PhWidgets::detail::def_help::Define::Boolean
  : public PhWidgets::detail::def_orig::Boolean< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisCallbacks::Callback` {#struct_ph_widgets_1_1_widget_1_1_this_callbacks_1_1_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::Callback` {#struct_ph_widgets_1_1_widget_1_1_callback}

```
struct PhWidgets::Widget::Callback
  : public PhWidgets::Widget::ThisCallbacks::Callback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::Callback` {#struct_ph_widgets_1_1_basic_1_1_callback}

```
struct PhWidgets::Basic::Callback
  : public ArgumentsEx< ThisCallbacks::Callback >
  : public PhWidgets::Widget::Callback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisCallbacks::Callback` {#struct_ph_widgets_1_1_container_1_1_this_callbacks_1_1_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisCallbacks::Callback` {#struct_ph_widgets_1_1_basic_1_1_this_callbacks_1_1_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::ThisCallbacks::Callback` {#struct_ph_widgets_1_1_numeric_float_1_1_this_callbacks_1_1_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::Callback` {#struct_ph_widgets_1_1_numeric_float_1_1_callback}

```
struct PhWidgets::NumericFloat::Callback
  : public ArgumentsEx< ThisCallbacks::Callback >
  : public Callback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericInteger::ThisCallbacks::Callback` {#struct_ph_widgets_1_1_numeric_integer_1_1_this_callbacks_1_1_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericInteger::Callback` {#struct_ph_widgets_1_1_numeric_integer_1_1_callback}

```
struct PhWidgets::NumericInteger::Callback
  : public ArgumentsEx< ThisCallbacks::Callback >
  : public Callback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::Callback` {#struct_ph_widgets_1_1_container_1_1_callback}

```
struct PhWidgets::Container::Callback
  : public ArgumentsEx< ThisCallbacks::Callback >
  : public PhWidgets::Basic::Callback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Text::ThisCallbacks::Callback` {#struct_ph_widgets_1_1_text_1_1_this_callbacks_1_1_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Text::Callback` {#struct_ph_widgets_1_1_text_1_1_callback}

```
struct PhWidgets::Text::Callback
  : public ArgumentsEx< ThisCallbacks::Callback >
  : public PhWidgets::Basic::Callback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::OnOffButton::ThisCallbacks::Callback` {#struct_ph_widgets_1_1_on_off_button_1_1_this_callbacks_1_1_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Timer::ThisCallbacks::Callback` {#struct_ph_widgets_1_1_timer_1_1_this_callbacks_1_1_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::OnOffButton::Callback` {#struct_ph_widgets_1_1_on_off_button_1_1_callback}

```
struct PhWidgets::OnOffButton::Callback
  : public ArgumentsEx< ThisCallbacks::Callback >
  : public Callback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Timer::Callback` {#struct_ph_widgets_1_1_timer_1_1_callback}

```
struct PhWidgets::Timer::Callback
  : public ArgumentsEx< ThisCallbacks::Callback >
  : public PhWidgets::Widget::Callback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::Callbacks` {#struct_ph_widgets_1_1_widget_1_1_callbacks}

```
struct PhWidgets::Widget::Callbacks
  : public PhWidgets::Widget::RawCallback
  : public PhWidgets::Widget::Callback
  : public PhWidgets::Widget::HotkeyCallback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::Callbacks` {#struct_ph_widgets_1_1_basic_1_1_callbacks}

```
struct PhWidgets::Basic::Callbacks
  : public PhWidgets::Basic::Callback
  : public PhWidgets::Widget::Callbacks
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::Callbacks` {#struct_ph_widgets_1_1_numeric_float_1_1_callbacks}

```
struct PhWidgets::NumericFloat::Callbacks
  : public PhWidgets::NumericFloat::Callback
  : public PhWidgets::Basic::Callbacks
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericInteger::Callbacks` {#struct_ph_widgets_1_1_numeric_integer_1_1_callbacks}

```
struct PhWidgets::NumericInteger::Callbacks
  : public PhWidgets::NumericInteger::Callback
  : public Callbacks
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::Callbacks` {#struct_ph_widgets_1_1_container_1_1_callbacks}

```
struct PhWidgets::Container::Callbacks
  : public PhWidgets::Container::Callback
  : public PhWidgets::Basic::Callbacks
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Text::Callbacks` {#struct_ph_widgets_1_1_text_1_1_callbacks}

```
struct PhWidgets::Text::Callbacks
  : public PhWidgets::Text::Callback
  : public Callbacks
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::OnOffButton::Callbacks` {#struct_ph_widgets_1_1_on_off_button_1_1_callbacks}

```
struct PhWidgets::OnOffButton::Callbacks
  : public PhWidgets::OnOffButton::Callback
  : public PhWidgets::Basic::Callbacks
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Timer::Callbacks` {#struct_ph_widgets_1_1_timer_1_1_callbacks}

```
struct PhWidgets::Timer::Callbacks
  : public PhWidgets::Timer::Callback
  : public PhWidgets::Widget::Callbacks
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Color` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_color}

```
struct PhWidgets::detail::def_help::Define::Color
  : public PhWidgets::detail::def_orig::Color< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Complex` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_complex}

```
struct PhWidgets::detail::def_help::Define::Complex
  : public PhWidgets::detail::def_orig::Complex< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::ResourceFrom::Define` {#struct_ph_widgets_1_1_resource_from_1_1_define}

```
struct PhWidgets::ResourceFrom::Define
  : public PhWidgets::detail::def_help::Define< PrevT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Flag` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_flag}

```
struct PhWidgets::detail::def_help::Define::Flag
  : public PhWidgets::detail::def_orig::Flag< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Function` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_function}

```
struct PhWidgets::detail::def_help::Define::Function
  : public PhWidgets::detail::def_orig::Function< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisCallbacks::HotkeyCallback` {#struct_ph_widgets_1_1_widget_1_1_this_callbacks_1_1_hotkey_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::HotkeyCallback` {#struct_ph_widgets_1_1_widget_1_1_hotkey_callback}

```
struct PhWidgets::Widget::HotkeyCallback
  : public PhWidgets::Widget::ThisCallbacks::HotkeyCallback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `nullptr_t::identity` {#structnullptr__t_1_1identity}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Image` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_image}

```
struct PhWidgets::detail::def_help::Define::Image
  : public PhWidgets::detail::def_orig::Image< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Link` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_link}

```
struct PhWidgets::detail::def_help::Define::Link
  : public PhWidgets::detail::def_orig::Link< PrevT, LinkT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Pointer` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_pointer}

```
struct PhWidgets::detail::def_help::Define::Pointer
  : public PhWidgets::detail::def_orig::Pointer< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisCallbacks::RawCallback` {#struct_ph_widgets_1_1_widget_1_1_this_callbacks_1_1_raw_callback}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::RawCallback` {#struct_ph_widgets_1_1_widget_1_1_raw_callback}

```
struct PhWidgets::Widget::RawCallback
  : public PhWidgets::Widget::ThisCallbacks::RawCallback
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::struct_type, ResourceT >::remove_p` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_baff909f9802eaaccf3ce0ce6d0cd65d}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::WidgetArgument< ArgT, WidgetResourceGroupType::WidgetArgumentGroupType::struct_type, ResourceT >::remove_p< T * >` {#struct_ph_widgets_1_1detail_1_1_widget_argument_3_01_arg_t_00_01_widget_resource_group_type_1_1_3affc664fd796ab51042d0445ef4c450}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Scalar` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_scalar}

```
struct PhWidgets::detail::def_help::Define::Scalar
  : public PhWidgets::detail::def_orig::Scalar< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::SignUnsignChooser< false >::Signed` {#structstd_1_1detail_1_1_sign_unsign_chooser_3_01false_01_4_1_1_signed}

```
struct std::detail::SignUnsignChooser< false >::Signed
  : public std::detail::is_floating_point< T >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::SignUnsignChooser< true >::Signed` {#structstd_1_1detail_1_1_sign_unsign_chooser_3_01true_01_4_1_1_signed}

```
struct std::detail::SignUnsignChooser< true >::Signed
  : public std::Cat_base< SignedComparer< remove_cv< T >::type >::value >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::String` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_string}

```
struct PhWidgets::detail::def_help::Define::String
  : public PhWidgets::detail::def_orig::String< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_help::Define::Struct` {#struct_ph_widgets_1_1detail_1_1def__help_1_1_define_1_1_struct}

```
struct PhWidgets::detail::def_help::Define::Struct
  : public PhWidgets::detail::def_orig::Struct< PrevT, ArgT, ResourceT >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Label::ThisArgs` {#struct_ph_widgets_1_1_label_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Button::ThisArgs` {#struct_ph_widgets_1_1_button_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Timer::ThisArgs` {#struct_ph_widgets_1_1_timer_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisArgs` {#struct_ph_widgets_1_1_widget_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisArgs` {#struct_ph_widgets_1_1_basic_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericInteger::ThisArgs` {#struct_ph_widgets_1_1_numeric_integer_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::ThisArgs` {#struct_ph_widgets_1_1_numeric_float_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::OnOffButton::ThisArgs` {#struct_ph_widgets_1_1_on_off_button_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisArgs` {#struct_ph_widgets_1_1_container_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Text::ThisArgs` {#struct_ph_widgets_1_1_text_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::ToggleButton::ThisArgs` {#struct_ph_widgets_1_1_toggle_button_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Numeric::ThisArgs` {#struct_ph_widgets_1_1_numeric_1_1_this_args}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Basic::ThisCallbacks` {#struct_ph_widgets_1_1_basic_1_1_this_callbacks}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericFloat::ThisCallbacks` {#struct_ph_widgets_1_1_numeric_float_1_1_this_callbacks}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Timer::ThisCallbacks` {#struct_ph_widgets_1_1_timer_1_1_this_callbacks}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Text::ThisCallbacks` {#struct_ph_widgets_1_1_text_1_1_this_callbacks}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::OnOffButton::ThisCallbacks` {#struct_ph_widgets_1_1_on_off_button_1_1_this_callbacks}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Widget::ThisCallbacks` {#struct_ph_widgets_1_1_widget_1_1_this_callbacks}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::Container::ThisCallbacks` {#struct_ph_widgets_1_1_container_1_1_this_callbacks}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::NumericInteger::ThisCallbacks` {#struct_ph_widgets_1_1_numeric_integer_1_1_this_callbacks}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::SignUnsignChooser< false >::Unsigned` {#structstd_1_1detail_1_1_sign_unsign_chooser_3_01false_01_4_1_1_unsigned}

```
struct std::detail::SignUnsignChooser< false >::Unsigned
  : public std::integral_constant< bool, false >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `std::detail::SignUnsignChooser< true >::Unsigned` {#structstd_1_1detail_1_1_sign_unsign_chooser_3_01true_01_4_1_1_unsigned}

```
struct std::detail::SignUnsignChooser< true >::Unsigned
  : public std::Cat_base< UnsignedComparer< remove_cv< T >::type >::value >
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::WidgetResourceGroupType::WidgetArgumentGroupType` {#struct_ph_widgets_1_1_widget_resource_group_type_1_1_widget_argument_group_type}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksT, ArgT, ResourceGroupT, ResourceT >::WidgetArguments` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197}

```
struct PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksT, ArgT, ResourceGroupT, ResourceT >::WidgetArguments
  : protected PhWidgets::detail::WidgetArgumentsBase
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197_1af9ba85a380e68b01238a9f2e0454876f)`(const ArgT indx) const` | 
`protected inline  `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197_1add6619e1ede19c517249573de31f59d5)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197_1ac8987fa48bdcbd5d514e5fbd6810feb7)`()` | 

## Members

#### `public inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197_1af9ba85a380e68b01238a9f2e0454876f)`(const ArgT indx) const` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197_1af9ba85a380e68b01238a9f2e0454876f}

#### `protected inline  `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197_1add6619e1ede19c517249573de31f59d5)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197_1add6619e1ede19c517249573de31f59d5}

#### `protected inline  `[`~WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197_1ac8987fa48bdcbd5d514e5fbd6810feb7)`()` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgd2643eb865ee61f00871679414e33197_1ac8987fa48bdcbd5d514e5fbd6810feb7}

# struct `PhWidgets::detail::def_orig::ArgumentType::WidgetArguments` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments}

```
struct PhWidgets::detail::def_orig::ArgumentType::WidgetArguments
  : public WidgetArgumentsT
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments_1a8c6a529d08df9ccd98816cffe8839d03)`(const ArgT indx) const` | 
`protected inline  `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments_1a5c3f6c65e1c7b6d68803a1c8fdd8ff0a)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments_1aaf261a9cf4b17d59eade315dc0171801)`()` | 

## Members

#### `public inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments_1a8c6a529d08df9ccd98816cffe8839d03)`(const ArgT indx) const` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments_1a8c6a529d08df9ccd98816cffe8839d03}

#### `protected inline  `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments_1a5c3f6c65e1c7b6d68803a1c8fdd8ff0a)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments_1a5c3f6c65e1c7b6d68803a1c8fdd8ff0a}

#### `protected inline  `[`~WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments_1aaf261a9cf4b17d59eade315dc0171801)`()` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_1_1_widget_arguments_1aaf261a9cf4b17d59eade315dc0171801}

# struct `PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsT, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >::WidgetArguments` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c}

```
struct PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsT, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >::WidgetArguments
  : public WidgetArgumentsT
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c_1ab08e8ea8f91aa2af7d8115cc1f924865)`(const ArgT indx) const` | 
`protected inline  `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c_1afb8e7ec09266d4860c3d00f19437f100)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c_1a031e0ac20dcb8a89f01a31ac2a0a2e36)`()` | 

## Members

#### `public inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c_1ab08e8ea8f91aa2af7d8115cc1f924865)`(const ArgT indx) const` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c_1ab08e8ea8f91aa2af7d8115cc1f924865}

#### `protected inline  `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c_1afb8e7ec09266d4860c3d00f19437f100)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c_1afb8e7ec09266d4860c3d00f19437f100}

#### `protected inline  `[`~WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c_1a031e0ac20dcb8a89f01a31ac2a0a2e36)`()` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_t_00_01_widget_d9b21dad9111c8d13df8d04bb7cec99c_1a031e0ac20dcb8a89f01a31ac2a0a2e36}

# struct `PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >::WidgetArguments` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f}

```
struct PhWidgets::detail::def_orig::ArgumentType< WidgetArgumentsBase, WidgetCallbacksBase, ArgT, ResourceGroupT, ResourceT >::WidgetArguments
  : protected PhWidgets::detail::WidgetArgumentsBase
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f_1a152b28cf9cd0f9c8e8720726bbb41371)`(const ArgT indx) const` | 
`protected inline  `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f_1a9b18314795518a47d70a5985a87a69e0)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f_1a144fe644a10270a294d80bebf481eb02)`()` | 

## Members

#### `public inline `[`WidgetArgument`](#struct_ph_widgets_1_1detail_1_1_widget_argument)`< ArgT, ResourceGroupT, ResourceT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f_1a152b28cf9cd0f9c8e8720726bbb41371)`(const ArgT indx) const` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f_1a152b28cf9cd0f9c8e8720726bbb41371}

#### `protected inline  `[`WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f_1a9b18314795518a47d70a5985a87a69e0)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f_1a9b18314795518a47d70a5985a87a69e0}

#### `protected inline  `[`~WidgetArguments`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f_1a144fe644a10270a294d80bebf481eb02)`()` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_argument_type_3_01_widget_arguments_base_00_01_widgc6fd5e59211b6fa2d966187a810f6c6f_1a144fe644a10270a294d80bebf481eb02}

# struct `PhWidgets::WidgetResourceGroupType::WidgetCallbackGroupType` {#struct_ph_widgets_1_1_widget_resource_group_type_1_1_widget_callback_group_type}

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------

## Members

# struct `PhWidgets::detail::def_orig::LinkType< WidgetArgumentsT, WidgetCallbacksBase, LinkT, ResourceGroupT >::WidgetCallbacks` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145}

```
struct PhWidgets::detail::def_orig::LinkType< WidgetArgumentsT, WidgetCallbacksBase, LinkT, ResourceGroupT >::WidgetCallbacks
  : protected PhWidgets::detail::WidgetCallbacksBase
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceGroupT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145_1a36c3c288441166fe5d07c66d98e255df)`(const LinkT indx) const` | 
`protected inline  `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145_1ad25efd0a7751de0ed14e38fffbed9262)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145_1afca5e42558002e219efe2881482b6bb9)`()` | 

## Members

#### `public inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceGroupT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145_1a36c3c288441166fe5d07c66d98e255df)`(const LinkT indx) const` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145_1a36c3c288441166fe5d07c66d98e255df}

#### `protected inline  `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145_1ad25efd0a7751de0ed14e38fffbed9262)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145_1ad25efd0a7751de0ed14e38fffbed9262}

#### `protected inline  `[`~WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145_1afca5e42558002e219efe2881482b6bb9)`()` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_t_00_01_widget_call05c03cac697cf061c6a1db489f2ad145_1afca5e42558002e219efe2881482b6bb9}

# struct `PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksBase, LinkT, ResourceGroupT >::WidgetCallbacks` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23}

```
struct PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksBase, LinkT, ResourceGroupT >::WidgetCallbacks
  : protected PhWidgets::detail::WidgetCallbacksBase
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceGroupT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23_1a336583a7b41415ec06b00916db29521b)`(const LinkT indx) const` | 
`protected inline  `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23_1a6828c43ae2d0fb0fef0dfbe7659d3f02)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23_1aa9222e4097df8e7e9a434b6c28ccbc3b)`()` | 

## Members

#### `public inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceGroupT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23_1a336583a7b41415ec06b00916db29521b)`(const LinkT indx) const` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23_1a336583a7b41415ec06b00916db29521b}

#### `protected inline  `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23_1a6828c43ae2d0fb0fef0dfbe7659d3f02)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23_1a6828c43ae2d0fb0fef0dfbe7659d3f02}

#### `protected inline  `[`~WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23_1aa9222e4097df8e7e9a434b6c28ccbc3b)`()` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_ce3bdc1b28da7f82591fac42471b82b23_1aa9222e4097df8e7e9a434b6c28ccbc3b}

# struct `PhWidgets::detail::def_orig::LinkType::WidgetCallbacks` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks}

```
struct PhWidgets::detail::def_orig::LinkType::WidgetCallbacks
  : public WidgetCallbacksT
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceGroupT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks_1a087754c9f67afac483c77462a23333f3)`(const LinkT indx) const` | 
`protected inline  `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks_1ab803ec941351d8aa750f5e736d58e199)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks_1a448677211020189a2b2b7f678c4e061c)`()` | 

## Members

#### `public inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceGroupT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks_1a087754c9f67afac483c77462a23333f3)`(const LinkT indx) const` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks_1a087754c9f67afac483c77462a23333f3}

#### `protected inline  `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks_1ab803ec941351d8aa750f5e736d58e199)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks_1ab803ec941351d8aa750f5e736d58e199}

#### `protected inline  `[`~WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks_1a448677211020189a2b2b7f678c4e061c)`()` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_1_1_widget_callbacks_1a448677211020189a2b2b7f678c4e061c}

# struct `PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksT, LinkT, ResourceGroupT >::WidgetCallbacks` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e}

```
struct PhWidgets::detail::def_orig::LinkType< WidgetArgumentsBase, WidgetCallbacksT, LinkT, ResourceGroupT >::WidgetCallbacks
  : public WidgetCallbacksT
```  

## Summary

 Members                        | Descriptions                                
--------------------------------|---------------------------------------------
`public inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceGroupT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e_1a9ad6fe9088d2882792b6866b531b5d8e)`(const LinkT indx) const` | 
`protected inline  `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e_1af539e90acb7f3f2e3848976ca534467f)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` | 
`protected inline  `[`~WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e_1a9a97cc64115e3ada5ba56d6bb8787638)`()` | 

## Members

#### `public inline `[`WidgetCallback`](#struct_ph_widgets_1_1detail_1_1_widget_callback)`< LinkT, ResourceGroupT > `[`operator[]`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e_1a9ad6fe9088d2882792b6866b531b5d8e)`(const LinkT indx) const` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e_1a9ad6fe9088d2882792b6866b531b5d8e}

#### `protected inline  `[`WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e_1af539e90acb7f3f2e3848976ca534467f)`(`[`IPtWidget`](#class_ph_widgets_1_1detail_1_1_i_pt_widget)` * widget)` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e_1af539e90acb7f3f2e3848976ca534467f}

#### `protected inline  `[`~WidgetCallbacks`](#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e_1a9a97cc64115e3ada5ba56d6bb8787638)`()` {#struct_ph_widgets_1_1detail_1_1def__orig_1_1_link_type_3_01_widget_arguments_base_00_01_widget_c2b6fe84e745807354dae02e1e929fa6e_1a9a97cc64115e3ada5ba56d6bb8787638}

Generated by [Moxygen](https://sourcey.com/moxygen)