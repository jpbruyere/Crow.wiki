



**namespace**:  `Cairo`


#### Inheritance Hierarchy

- `NativeMethods`
#### Syntax

```csharp
public class NativeMethods
```
#### Constructors

| :white_large_square: | prototype | description
| --- | --- | --- |
#### Properties

| :white_large_square: | name | description |
| --- | --- | --- |
#### Methods

| :white_large_square: | prototype | description |
| --- | --- | --- |
| [[/images/method.jpg]] | `IntPtr cairo_append_path(IntPtr cr, IntPtr path)` | __ |
| [[/images/method.jpg]] | `void cairo_arc(IntPtr cr, double xc, double yc, double radius, double angle1, double angle2)` | __ |
| [[/images/method.jpg]] | `void cairo_arc_negative(IntPtr cr, double xc, double yc, double radius, double angle1, double angle2)` | __ |
| [[/images/method.jpg]] | `void cairo_clip(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_clip_extents(IntPtr cr, out double x1, out double y1, out double x2, out double y2)` | __ |
| [[/images/method.jpg]] | `void cairo_clip_preserve(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_close_path(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_copy_clip_rectangle_list(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_copy_page(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_copy_path(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_copy_path_flat(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_create(IntPtr target)` | __ |
| [[/images/method.jpg]] | `void cairo_curve_to(IntPtr cr, double x1, double y1, double x2, double y2, double x3, double y3)` | __ |
| [[/images/method.jpg]] | `void cairo_debug_reset_static_data()` | __ |
| [[/images/method.jpg]] | `void cairo_destroy(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `Status cairo_device_acquire(IntPtr device)` | __ |
| [[/images/method.jpg]] | `void cairo_device_destroy(IntPtr device)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_device_reference(IntPtr device)` | __ |
| [[/images/method.jpg]] | `void cairo_device_release(IntPtr device)` | __ |
| [[/images/method.jpg]] | `Status cairo_device_status(IntPtr device)` | __ |
| [[/images/method.jpg]] | `void cairo_device_to_user(IntPtr cr, ref double x, ref double y)` | __ |
| [[/images/method.jpg]] | `void cairo_device_to_user_distance(IntPtr cr, ref double dx, ref double dy)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_directfb_surface_create(IntPtr dfb, IntPtr surface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_drm_device_default()` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_drm_device_get(IntPtr udev_device)` | __ |
| [[/images/method.jpg]] | `int cairo_drm_device_get_fd(IntPtr cairo_device)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_drm_device_get_for_fd(int fd)` | __ |
| [[/images/method.jpg]] | `void cairo_drm_device_throttle(IntPtr cairo_device)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_drm_surface_create(IntPtr cairo_device, Format format, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_drm_surface_create_for_name(IntPtr cairo_device, uint name, Format format, int width, int height, int stride)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_drm_surface_create_from_cacheable_image(IntPtr cairo_device, IntPtr imageSurface)` | __ |
| [[/images/method.jpg]] | `Status cairo_drm_surface_enable_scan_out(IntPtr drmSurface)` | __ |
| [[/images/method.jpg]] | `Format cairo_drm_surface_get_format(IntPtr drmSurface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_drm_surface_get_handle(IntPtr drmSurface)` | __ |
| [[/images/method.jpg]] | `int cairo_drm_surface_get_height(IntPtr drmSurface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_drm_surface_get_name(IntPtr drmSurface)` | __ |
| [[/images/method.jpg]] | `int cairo_drm_surface_get_stride(IntPtr drmSurface)` | __ |
| [[/images/method.jpg]] | `int cairo_drm_surface_get_width(IntPtr drmSurface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_drm_surface_map_to_image(IntPtr drmSurface)` | __ |
| [[/images/method.jpg]] | `void cairo_drm_surface_unmap(IntPtr drmSurface, IntPtr imageSurface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_egl_device_create(IntPtr dpy, IntPtr gl_ctx)` | __ |
| [[/images/method.jpg]] | `void cairo_fill(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_fill_extents(IntPtr cr, out double x1, out double y1, out double x2, out double y2)` | __ |
| [[/images/method.jpg]] | `void cairo_fill_preserve(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_font_extents(IntPtr cr, out FontExtents extents)` | __ |
| [[/images/method.jpg]] | `void cairo_font_face_destroy(IntPtr font_face)` | __ |
| [[/images/method.jpg]] | `uint cairo_font_face_get_reference_count(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `FontType cairo_font_face_get_type(IntPtr font_face)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_font_face_reference(IntPtr font_face)` | __ |
| [[/images/method.jpg]] | `Status cairo_font_face_status(IntPtr font_face)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_font_options_copy(IntPtr original)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_font_options_create()` | __ |
| [[/images/method.jpg]] | `void cairo_font_options_destroy(IntPtr options)` | __ |
| [[/images/method.jpg]] | `bool cairo_font_options_equal(IntPtr options, IntPtr other)` | __ |
| [[/images/method.jpg]] | `Antialias cairo_font_options_get_antialias(IntPtr options)` | __ |
| [[/images/method.jpg]] | `HintMetrics cairo_font_options_get_hint_metrics(IntPtr options)` | __ |
| [[/images/method.jpg]] | `HintStyle cairo_font_options_get_hint_style(IntPtr options)` | __ |
| [[/images/method.jpg]] | `SubpixelOrder cairo_font_options_get_subpixel_order(IntPtr options)` | __ |
| [[/images/method.jpg]] | `long cairo_font_options_hash(IntPtr options)` | __ |
| [[/images/method.jpg]] | `void cairo_font_options_merge(IntPtr options, IntPtr other)` | __ |
| [[/images/method.jpg]] | `void cairo_font_options_set_antialias(IntPtr options, Antialias aa)` | __ |
| [[/images/method.jpg]] | `void cairo_font_options_set_hint_metrics(IntPtr options, HintMetrics metrics)` | __ |
| [[/images/method.jpg]] | `void cairo_font_options_set_hint_style(IntPtr options, HintStyle style)` | __ |
| [[/images/method.jpg]] | `void cairo_font_options_set_subpixel_order(IntPtr options, SubpixelOrder order)` | __ |
| [[/images/method.jpg]] | `Status cairo_font_options_status(IntPtr options)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_ft_font_face_create_for_ft_face(IntPtr face, int load_flags)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_ft_font_face_create_for_pattern(IntPtr fc_pattern)` | __ |
| [[/images/method.jpg]] | `void cairo_ft_font_options_substitute(FontOptions options, IntPtr pattern)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_ft_scaled_font_lock_face(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `void cairo_ft_scaled_font_unlock_face(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `Antialias cairo_get_antialias(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_get_current_point(IntPtr cr, out double x, out double y)` | __ |
| [[/images/method.jpg]] | `void cairo_get_dash(IntPtr cr, IntPtr dashes, out double offset)` | __ |
| [[/images/method.jpg]] | `int cairo_get_dash_count(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `FillRule cairo_get_fill_rule(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_get_font_face(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_get_font_matrix(IntPtr cr, out Matrix matrix)` | __ |
| [[/images/method.jpg]] | `void cairo_get_font_options(IntPtr cr, IntPtr options)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_get_group_target(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `LineCap cairo_get_line_cap(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `LineJoin cairo_get_line_join(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `double cairo_get_line_width(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_get_matrix(IntPtr cr, Matrix matrix)` | __ |
| [[/images/method.jpg]] | `double cairo_get_miter_limit(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `Operator cairo_get_operator(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `uint cairo_get_reference_count(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_get_scaled_font(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_get_source(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_get_target(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `double cairo_get_tolerance(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_gl_device_set_thread_aware(IntPtr device, int value)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_gl_surface_create(IntPtr device, uint content, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_gl_surface_create_for_dc(IntPtr device, IntPtr hdc, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_gl_surface_create_for_egl(IntPtr device, IntPtr eglSurface, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_gl_surface_create_for_texture(IntPtr device, uint content, uint tex, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_gl_surface_create_for_window(IntPtr device, IntPtr window, int width, int height)` | __ |
| [[/images/method.jpg]] | `int cairo_gl_surface_get_height(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `int cairo_gl_surface_get_width(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_gl_surface_set_size(IntPtr surface, int width, int height)` | __ |
| [[/images/method.jpg]] | `void cairo_gl_surface_swapbuffers(IntPtr surf)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_glitz_surface_create(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_glx_device_create(IntPtr dpy, IntPtr gl_ctx)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_glx_device_get_context(IntPtr device)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_glx_device_get_display(IntPtr device)` | __ |
| [[/images/method.jpg]] | `void cairo_glyph_extents(IntPtr cr, IntPtr glyphs, int num_glyphs, out TextExtents extents)` | __ |
| [[/images/method.jpg]] | `void cairo_glyph_path(IntPtr cr, IntPtr glyphs, int num_glyphs)` | __ |
| [[/images/method.jpg]] | `bool cairo_has_current_point(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_identity_matrix(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_image_surface_create(Cairo.Format format, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_image_surface_create_for_data(byte[] data, Cairo.Format format, int width, int height, int stride)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_image_surface_create_for_data(IntPtr data, Cairo.Format format, int width, int height, int stride)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_image_surface_create_from_png(string filename)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_image_surface_get_data(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `Format cairo_image_surface_get_format(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `int cairo_image_surface_get_height(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `int cairo_image_surface_get_stride(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `int cairo_image_surface_get_width(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `bool cairo_in_clip(IntPtr cr, double x, double y)` | __ |
| [[/images/method.jpg]] | `bool cairo_in_fill(IntPtr cr, double x, double y)` | __ |
| [[/images/method.jpg]] | `bool cairo_in_stroke(IntPtr cr, double x, double y)` | __ |
| [[/images/method.jpg]] | `void cairo_line_to(IntPtr cr, double x, double y)` | __ |
| [[/images/method.jpg]] | `void cairo_mask(IntPtr cr, IntPtr pattern)` | __ |
| [[/images/method.jpg]] | `void cairo_mask_surface(IntPtr cr, IntPtr surface, double x, double y)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_init(Matrix matrix, double xx, double yx, double xy, double yy, double x0, double y0)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_init_identity(Matrix matrix)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_init_rotate(Matrix matrix, double radians)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_init_scale(Matrix matrix, double sx, double sy)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_init_translate(Matrix matrix, double tx, double ty)` | __ |
| [[/images/method.jpg]] | `Status cairo_matrix_invert(Matrix matrix)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_multiply(Matrix result, Matrix a, Matrix b)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_rotate(Matrix matrix, double radians)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_scale(Matrix matrix, double sx, double sy)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_transform_distance(Matrix matrix, ref double dx, ref double dy)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_transform_point(Matrix matrix, ref double x, ref double y)` | __ |
| [[/images/method.jpg]] | `void cairo_matrix_translate(Matrix matrix, double tx, double ty)` | __ |
| [[/images/method.jpg]] | `void cairo_move_to(IntPtr cr, double x, double y)` | __ |
| [[/images/method.jpg]] | `void cairo_new_path(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_new_sub_path(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_paint(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_paint_with_alpha(IntPtr cr, double alpha)` | __ |
| [[/images/method.jpg]] | `void cairo_path_destroy(IntPtr path)` | __ |
| [[/images/method.jpg]] | `void cairo_pattern_add_color_stop_rgb(IntPtr pattern, double offset, double red, double green, double blue)` | __ |
| [[/images/method.jpg]] | `void cairo_pattern_add_color_stop_rgba(IntPtr pattern, double offset, double red, double green, double blue, double alpha)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_pattern_create_for_surface(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_pattern_create_linear(double x0, double y0, double x1, double y1)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_pattern_create_radial(double cx0, double cy0, double radius0, double cx1, double cy1, double radius1)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_pattern_create_rgb(double r, double g, double b)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_pattern_create_rgba(double r, double g, double b, double a)` | __ |
| [[/images/method.jpg]] | `void cairo_pattern_destroy(IntPtr pattern)` | __ |
| [[/images/method.jpg]] | `Status cairo_pattern_get_color_stop_count(IntPtr pattern, out int count)` | __ |
| [[/images/method.jpg]] | `Status cairo_pattern_get_color_stop_rgba(IntPtr pattern, int index, out double offset, out double red, out double green, out double blue, out double alpha)` | __ |
| [[/images/method.jpg]] | `Extend cairo_pattern_get_extend(IntPtr pattern)` | __ |
| [[/images/method.jpg]] | `Filter cairo_pattern_get_filter(IntPtr pattern)` | __ |
| [[/images/method.jpg]] | `Status cairo_pattern_get_linear_points(IntPtr pattern, out double x0, out double y0, out double x1, out double y1)` | __ |
| [[/images/method.jpg]] | `void cairo_pattern_get_matrix(IntPtr pattern, Matrix matrix)` | __ |
| [[/images/method.jpg]] | `Status cairo_pattern_get_radial_circles(IntPtr pattern, out double x0, out double y0, out double r0, out double x1, out double y1, out double r1)` | __ |
| [[/images/method.jpg]] | `Status cairo_pattern_get_rgba(IntPtr pattern, out double red, out double green, out double blue, out double alpha)` | __ |
| [[/images/method.jpg]] | `Status cairo_pattern_get_surface(IntPtr pattern, out IntPtr surface)` | __ |
| [[/images/method.jpg]] | `PatternType cairo_pattern_get_type(IntPtr pattern)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_pattern_reference(IntPtr pattern)` | __ |
| [[/images/method.jpg]] | `void cairo_pattern_set_extend(IntPtr pattern, Extend extend)` | __ |
| [[/images/method.jpg]] | `void cairo_pattern_set_filter(IntPtr pattern, Filter filter)` | __ |
| [[/images/method.jpg]] | `void cairo_pattern_set_matrix(IntPtr pattern, Matrix matrix)` | __ |
| [[/images/method.jpg]] | `Status cairo_pattern_status(IntPtr pattern)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_pdf_surface_create(string filename, double width, double height)` | __ |
| [[/images/method.jpg]] | `void cairo_pdf_surface_set_size(IntPtr surface, double x, double y)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_pop_group(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_pop_group_to_source(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_ps_surface_create(string filename, double width, double height)` | __ |
| [[/images/method.jpg]] | `void cairo_ps_surface_dsc_begin_page_setup(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_ps_surface_dsc_begin_setup(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_ps_surface_dsc_comment(IntPtr surface, string comment)` | __ |
| [[/images/method.jpg]] | `void cairo_ps_surface_set_size(IntPtr surface, double x, double y)` | __ |
| [[/images/method.jpg]] | `void cairo_push_group(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_push_group_with_content(IntPtr cr, Content content)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_quartz_surface_create(IntPtr context, bool flipped, int width, int height)` | __ |
| [[/images/method.jpg]] | `void cairo_rectangle(IntPtr cr, double x, double y, double width, double height)` | __ |
| [[/images/method.jpg]] | `void cairo_rectangle_list_destroy(IntPtr rectangle_list)` | __ |
| [[/images/method.jpg]] | `void cairo_reference(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `bool cairo_region_contains_point(IntPtr region, int x, int y)` | __ |
| [[/images/method.jpg]] | `RegionOverlap cairo_region_contains_rectangle(IntPtr region, ref Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_region_copy(IntPtr original)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_region_create()` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_region_create_rectangle(ref Crow.Rectangle rect)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_region_create_rectangles(IntPtr rects, int count)` | __ |
| [[/images/method.jpg]] | `void cairo_region_destroy(IntPtr region)` | __ |
| [[/images/method.jpg]] | `bool cairo_region_equal(IntPtr a, IntPtr b)` | __ |
| [[/images/method.jpg]] | `void cairo_region_get_extents(IntPtr region, out Crow.Rectangle extents)` | __ |
| [[/images/method.jpg]] | `void cairo_region_get_rectangle(IntPtr region, int nth, out Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `Status cairo_region_intersect(IntPtr dst, IntPtr other)` | __ |
| [[/images/method.jpg]] | `Status cairo_region_intersect_rectangle(IntPtr dst, ref Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `bool cairo_region_is_empty(IntPtr region)` | __ |
| [[/images/method.jpg]] | `int cairo_region_num_rectangles(IntPtr region)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_region_reference(IntPtr region)` | __ |
| [[/images/method.jpg]] | `Status cairo_region_status(IntPtr region)` | __ |
| [[/images/method.jpg]] | `Status cairo_region_subtract(IntPtr dst, IntPtr other)` | __ |
| [[/images/method.jpg]] | `Status cairo_region_subtract_rectangle(IntPtr dst, ref Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `void cairo_region_translate(IntPtr region, int dx, int dy)` | __ |
| [[/images/method.jpg]] | `Status cairo_region_union(IntPtr dst, IntPtr other)` | __ |
| [[/images/method.jpg]] | `Status cairo_region_union_rectangle(IntPtr dst, ref Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `Status cairo_region_xor(IntPtr dst, IntPtr other)` | __ |
| [[/images/method.jpg]] | `Status cairo_region_xor_rectangle(IntPtr dst, ref Crow.Rectangle rectangle)` | __ |
| [[/images/method.jpg]] | `void cairo_rel_curve_to(IntPtr cr, double dx1, double dy1, double dx2, double dy2, double dx3, double dy3)` | __ |
| [[/images/method.jpg]] | `void cairo_rel_line_to(IntPtr cr, double dx, double dy)` | __ |
| [[/images/method.jpg]] | `void cairo_rel_move_to(IntPtr cr, double dx, double dy)` | __ |
| [[/images/method.jpg]] | `void cairo_reset_clip(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_restore(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_rotate(IntPtr cr, double angle)` | __ |
| [[/images/method.jpg]] | `void cairo_save(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_scale(IntPtr cr, double sx, double sy)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_scaled_font_create(IntPtr fontFace, Matrix matrix, Matrix ctm, IntPtr options)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_scaled_font_destroy(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `void cairo_scaled_font_extents(IntPtr scaled_font, out FontExtents extents)` | __ |
| [[/images/method.jpg]] | `void cairo_scaled_font_get_ctm(IntPtr scaled_font, out Matrix matrix)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_scaled_font_get_font_face(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `void cairo_scaled_font_get_font_matrix(IntPtr scaled_font, out Matrix matrix)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_scaled_font_get_font_options(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `FontType cairo_scaled_font_get_type(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `void cairo_scaled_font_glyph_extents(IntPtr scaled_font, IntPtr glyphs, int num_glyphs, out TextExtents extents)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_scaled_font_reference(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `Status cairo_scaled_font_status(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `void cairo_scaled_font_text_extents(IntPtr scaled_font, byte[] utf8, out TextExtents extents)` | __ |
| [[/images/method.jpg]] | `void cairo_select_font_face(IntPtr cr, string family, FontSlant slant, FontWeight weight)` | __ |
| [[/images/method.jpg]] | `void cairo_set_antialias(IntPtr cr, Antialias antialias)` | __ |
| [[/images/method.jpg]] | `void cairo_set_dash(IntPtr cr, double[] dashes, int ndash, double offset)` | __ |
| [[/images/method.jpg]] | `void cairo_set_fill_rule(IntPtr cr, Cairo.FillRule fill_rule)` | __ |
| [[/images/method.jpg]] | `void cairo_set_font_face(IntPtr cr, IntPtr fontFace)` | __ |
| [[/images/method.jpg]] | `void cairo_set_font_matrix(IntPtr cr, Matrix matrix)` | __ |
| [[/images/method.jpg]] | `void cairo_set_font_options(IntPtr cr, IntPtr options)` | __ |
| [[/images/method.jpg]] | `void cairo_set_font_size(IntPtr cr, double size)` | __ |
| [[/images/method.jpg]] | `void cairo_set_line_cap(IntPtr cr, LineCap line_cap)` | __ |
| [[/images/method.jpg]] | `void cairo_set_line_join(IntPtr cr, LineJoin line_join)` | __ |
| [[/images/method.jpg]] | `void cairo_set_line_width(IntPtr cr, double width)` | __ |
| [[/images/method.jpg]] | `void cairo_set_matrix(IntPtr cr, Matrix matrix)` | __ |
| [[/images/method.jpg]] | `void cairo_set_miter_limit(IntPtr cr, double limit)` | __ |
| [[/images/method.jpg]] | `void cairo_set_operator(IntPtr cr, Cairo.Operator op)` | __ |
| [[/images/method.jpg]] | `void cairo_set_scaled_font(IntPtr cr, IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `void cairo_set_source(IntPtr cr, IntPtr pattern)` | __ |
| [[/images/method.jpg]] | `void cairo_set_source_rgb(IntPtr cr, double red, double green, double blue)` | __ |
| [[/images/method.jpg]] | `void cairo_set_source_rgba(IntPtr cr, double red, double green, double blue, double alpha)` | __ |
| [[/images/method.jpg]] | `void cairo_set_source_surface(IntPtr cr, IntPtr surface, double x, double y)` | __ |
| [[/images/method.jpg]] | `void cairo_set_tolerance(IntPtr cr, double tolerance)` | __ |
| [[/images/method.jpg]] | `void cairo_show_glyphs(IntPtr ct, IntPtr glyphs, int num_glyphs)` | __ |
| [[/images/method.jpg]] | `void cairo_show_page(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_show_text(IntPtr cr, string str)` | __ |
| [[/images/method.jpg]] | `Status cairo_status(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_status_to_string(Status status)` | __ |
| [[/images/method.jpg]] | `void cairo_stroke(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `void cairo_stroke_extents(IntPtr cr, out double x1, out double y1, out double x2, out double y2)` | __ |
| [[/images/method.jpg]] | `void cairo_stroke_preserve(IntPtr cr)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_surface_create_similar(IntPtr surface, Cairo.Content content, int width, int height)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_destroy(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_finish(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_flush(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `Content cairo_surface_get_content(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_get_device_offset(IntPtr surface, out double x, out double y)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_get_font_options(IntPtr surface, IntPtr FontOptions)` | __ |
| [[/images/method.jpg]] | `uint cairo_surface_get_reference_count(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `SurfaceType cairo_surface_get_type(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_mark_dirty(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_mark_dirty_rectangle(IntPtr surface, int x, int y, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_surface_reference(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_set_device_offset(IntPtr surface, double x, double y)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_set_fallback_resolution(IntPtr surface, double x, double y)` | __ |
| [[/images/method.jpg]] | `Status cairo_surface_status(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_surface_write_to_png(IntPtr surface, string filename)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_svg_surface_create(string fileName, double width, double height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_svg_surface_restrict_to_version(IntPtr surface, SvgVersion version)` | __ |
| [[/images/method.jpg]] | `void cairo_text_extents(IntPtr cr, string txt, out TextExtents extents)` | __ |
| [[/images/method.jpg]] | `void cairo_text_path(IntPtr ct, byte[] utf8)` | __ |
| [[/images/method.jpg]] | `void cairo_transform(IntPtr cr, Matrix matrix)` | __ |
| [[/images/method.jpg]] | `void cairo_translate(IntPtr cr, double tx, double ty)` | __ |
| [[/images/method.jpg]] | `void cairo_user_to_device(IntPtr cr, ref double x, ref double y)` | __ |
| [[/images/method.jpg]] | `void cairo_user_to_device_distance(IntPtr cr, ref double dx, ref double dy)` | __ |
| [[/images/method.jpg]] | `int cairo_version()` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_version_string()` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_wgl_device_create(IntPtr hglrc)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_wgl_device_get_context(IntPtr device)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_win32_font_face_create_for_logfontw(IntPtr logfontw)` | __ |
| [[/images/method.jpg]] | `void cairo_win32_scaled_font_done_font(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `double cairo_win32_scaled_font_get_metrics_factor(IntPtr scaled_font)` | __ |
| [[/images/method.jpg]] | `Status cairo_win32_scaled_font_select_font(IntPtr scaled_font, IntPtr hdc)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_win32_surface_create(IntPtr hdc)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_win32_surface_create_with_ddb(IntPtr hdc, Format format, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_xcb_surface_create(IntPtr connection, uint drawable, IntPtr visual, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_xcb_surface_create_for_bitmap(IntPtr connection, uint bitmap, IntPtr screen, int width, int height)` | __ |
| [[/images/method.jpg]] | `void cairo_xcb_surface_set_size(IntPtr surface, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_xlib_surface_create(IntPtr display, IntPtr drawable, IntPtr visual, int width, int height)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_xlib_surface_create_for_bitmap(IntPtr display, IntPtr bitmap, IntPtr screen, int width, int height)` | __ |
| [[/images/method.jpg]] | `int cairo_xlib_surface_get_depth(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_xlib_surface_get_display(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_xlib_surface_get_drawable(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `int cairo_xlib_surface_get_height(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_xlib_surface_get_screen(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `IntPtr cairo_xlib_surface_get_visual(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `int cairo_xlib_surface_get_width(IntPtr surface)` | __ |
| [[/images/method.jpg]] | `void cairo_xlib_surface_set_drawable(IntPtr surface, IntPtr drawable, int width, int height)` | __ |
| [[/images/method.jpg]] | `void cairo_xlib_surface_set_size(IntPtr surface, int width, int height)` | __ |
| [[/images/method.jpg]] | `void crow_cairo_region_clear(IntPtr ctx, IntPtr reg)` | __ |
#### Events

| :white_large_square: | name | description |
| --- | --- | --- |
