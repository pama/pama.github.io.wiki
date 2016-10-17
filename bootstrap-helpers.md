create `app/helpers/bootstrap_helper.rb` and add:

``` ruby
module BootstrapHelper
  def bootstrap_class_for flash_type
    { notice: 'alert-success', success: 'alert-success', error: 'alert-danger', warning: 'alert-warning'}[flash_type.to_sym]
  end

  def flash_messages(opts = {})
    flash.each do |msg_type, message|
      concat(content_tag(:div, message, class: "text-center alert #{bootstrap_class_for(msg_type)} fade in") do
        concat content_tag(:button, 'x'.html_safe, class: 'close', data: {dismiss: 'alert'})
        concat message
      end)
      flash.clear
    end

    return nil
  end

  def nav_link(name, url, controller_name, &block)
    class_name = (params[:controller] == controller_name) ? 'active' : nil

    content_tag(:li, class: class_name) do
      link_to name, url, class: class_name, &block
    end
  end
end
```